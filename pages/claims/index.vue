<template>
  <div>
    <!-- Filters -->
    <FilterCard
      :title="$t('claims.filters')"
      :has-active-filters="hasActiveFilters"
      @apply-filters="applyFilters"
      @clear-filters="clearFilters"
    >
      <TopicFilter
        v-model="filters.topic_id"
        :label="$t('claims.topic')"
        :placeholder="$t('claims.selectTopic')"
      />
      
      <KeywordsFilter
        class="flex-1"
        v-model="filters.text"
        :label="$t('claims.text')"
        :placeholder="$t('claims.textPlaceholder')"
        @enter-pressed="applyFilters"
      />
      
      <RangeSlider
        class="flex-1"
        v-model="filters.range"
        :label="$t('claims.range')"
        :min="SCORE_MIN"
        :max="SCORE_MAX"
        :step="0.1"
      />

      <LanguageFilter
        class="w-full"
        v-model="filters.language"
        :label="$t('videos.language')"
        :placeholder="$t('videos.selectLanguage')"
        type="select"
      />

      <DateRangeFilter
        class="w-full md:w-80"
        v-model="filters.date_range"
        id="claims-date-range"
      />
    </FilterCard>

    <!-- Disclaimer -->
    <ClaimsDisclaimer />

    <!-- Claims List -->
    <div v-if="loading" class="flex justify-center items-center h-64">
      <div class="animate-spin rounded-full h-12 w-12 border-b-2 border-green-600"></div>
    </div>
    
    <div v-else>
      <!-- Topic Context -->
      <div v-if="currentTopic" class="mb-6 p-4 bg-stone-100 rounded-lg">
        <p class="text-sm text-emerald-800">
          {{ $t('claims.showingClaimsFor') }} <span class="font-semibold">{{ currentTopic.topic }}</span>
        </p>
      </div>

      <!-- Results Count -->
      <div class="mb-4 text-sm text-gray-600">
        {{ $t('claims.showingResults', { count: totalLabel }) }}
      </div>

      <!-- Claims Grid -->
      <div v-if="claims.data.length > 0" class="space-y-4 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-3 gap-4">
        <ClaimCard 
          v-for="claim in claims.data" 
          :key="claim.id" 
          :claim="claim"
          @navigate-to-video="goToVideo"
        />
      </div>
      
      <div v-else class="text-center py-12 text-gray-500">
        {{ $t('claims.noClaimsFound') }}
      </div>

      <!-- Pagination -->
      <Pagination 
        v-if="claims.total > claims.size" 
        v-slot="{ page }"
        :total="claims.total"
        :items-per-page="claims.size"
        :sibling-count="1"
        show-edges
        :default-page="claims.page"
        @update:page="loadPage"
        class="mt-8"
      >
        <PaginationContent v-slot="{ items }" class="flex items-center gap-1">
          <PaginationFirst />
          <PaginationPrevious />

          <template v-for="(item, index) in items">
            <PaginationItem v-if="item.type === 'page'" :key="index" :value="item.value" as-child>
              <Button 
                :variant="item.value === page ? 'default' : 'outline'" 
                size="sm"
                class="cursor-pointer"
                @click="loadPage(item.value)"
              >
                {{ item.value }}
              </Button>
            </PaginationItem>
            <PaginationEllipsis v-else :key="item.type" :index="index" />
          </template>

          <PaginationNext />
          <PaginationLast />
        </PaginationContent>
      </Pagination>
    </div>
  </div>
</template>

<script setup lang="ts">
import { apiService } from '~/services/api';
import type { Claim, PaginatedResponse, TopicWithStats } from '~/types/api';
import { useTopicsStore } from '~/stores/topics';
import { Button } from '~/components/ui/button';
import { Pagination, PaginationContent, PaginationItem, PaginationFirst, PaginationPrevious, PaginationNext, PaginationLast, PaginationEllipsis } from '~/components/ui/pagination';
import ClaimCard from '~/components/ClaimCard.vue';
import ClaimsDisclaimer from '~/components/ClaimsDisclaimer.vue';
import FilterCard from '~/components/filters/FilterCard.vue';
import TopicFilter from '~/components/filters/TopicFilter.vue';
import KeywordsFilter from '~/components/filters/KeywordsFilter.vue';
import LanguageFilter from '~/components/filters/LanguageFilter.vue';
import RangeSlider from '~/components/filters/RangeSlider.vue';
import DateRangeFilter from '~/components/filters/DateRangeFilter.vue';
import type { DateRange } from '~/types/filters';
import { startOfDayISO, endOfDayISO } from '~/utils/date';

definePageMeta({
  layout: 'default',
  middleware: 'auth'
});

// Priority score range: the slider spans the full scale, but claims are
// filtered from SCORE_DEFAULT_MIN upwards by default.
const SCORE_MIN = 0;
const SCORE_MAX = 5;
const SCORE_DEFAULT_MIN = 2.5;
const defaultRange = (): number[] => [SCORE_DEFAULT_MIN, SCORE_MAX];

const route = useRoute();
const router = useRouter();
const { $i18n } = useNuxtApp();
const topicsStore = useTopicsStore();
const { saveListState, restoreListState, clearListState } = useListStatePreservation('claims');

// Page title
const { setPageHeader, clearPageHeader } = usePageHeader();

// Data
const claims = ref<PaginatedResponse<Claim>>({
  data: [],
  total: 0,
  page: 1,
  size: 20
});
const loading = ref(true);

/** "10,000+" when the API stopped counting. */
const totalLabel = computed(() => {
  const count = new Intl.NumberFormat($i18n.locale.value).format(claims.value.total);
  return claims.value.total_capped ? $i18n.t('search.countCapped', { count }) : count;
});

const emptyDateRange = (): DateRange => ({ start: null, end: null });

// Filters - separate UI state from applied state
const filters = ref({
  topic_id: null as string | null,
  text: [] as string[],
  range: defaultRange(),
  language: 'all',
  date_range: emptyDateRange()
});

// Applied filters - these are the filters actually being used for data fetching
const appliedFilters = ref({
  topic_id: null as string | null,
  text: [] as string[],
  range: defaultRange(),
  language: 'all',
  date_range: emptyDateRange()
});

// Current topic is based on APPLIED filters, not UI filters
const currentTopic = computed(() => {
  if (!appliedFilters.value.topic_id || appliedFilters.value.topic_id === 'all') return null;
  return topicsStore.getTopicById(appliedFilters.value.topic_id);
});

const hasActiveFilters = computed(() => {
  // Only show "Clear all filters" when there are APPLIED filters (not default values)
  return (appliedFilters.value.topic_id !== null && appliedFilters.value.topic_id !== 'all') ||
         appliedFilters.value.text.length > 0 ||
         (appliedFilters.value.range[0] !== SCORE_DEFAULT_MIN || appliedFilters.value.range[1] !== SCORE_MAX) ||
         !!appliedFilters.value.date_range.start ||
         !!appliedFilters.value.date_range.end;
});

const updatePageHeader = () => {
  const topic = currentTopic.value;
  if (topic) {
    setPageHeader({ 
      title: `${topic.topic}: ${$i18n.t('claims.title')}`,
      subtitle: $i18n.t('claims.subtitle')
    });
  } else {
    setPageHeader({ 
      title: $i18n.t('claims.title'),
      subtitle: $i18n.t('claims.subtitle')
    });
  }
};

// Watch for topic changes to update header
watch(currentTopic, () => {
  updatePageHeader();
});

onMounted(async () => {
  // Load available topics for filter
  await topicsStore.fetchTopics();
  
  // Check if we have saved state from previous navigation (browser back button)
  const savedState = restoreListState();
  if (savedState) {
    // Restore pagination and filters from saved state
    claims.value.page = savedState.currentPage;
    filters.value = { ...filters.value, ...savedState.filters };
    appliedFilters.value = { ...appliedFilters.value, ...savedState.appliedFilters };
    
    // Clear saved state after restoring
    clearListState();
  } else {
    // No saved state, check for query params (direct navigation)
    const topicId = route.query.topic as string;
    if (topicId) {
      filters.value.topic_id = topicId;
      appliedFilters.value.topic_id = topicId;
    }
  }
  
  // Set page header based on whether we have a topic filter
  updatePageHeader();
  
  await loadClaims();
});

onBeforeUnmount(() => {
  clearPageHeader();
});

const loadClaims = async () => {
  try {
    loading.value = true;
    
    // Build API parameters
    const params: any = {
      limit: 20,
      offset: (claims.value.page - 1) * 20
    };
    
    // Add topic filter if set - use APPLIED filters
    if (appliedFilters.value.topic_id && appliedFilters.value.topic_id !== 'all') {
      params.topic_id = appliedFilters.value.topic_id;
    }
    
    // Add text search parameter if text filters are applied
    if (appliedFilters.value.text.length > 0) {
      params.text = appliedFilters.value.text.join(' ');
    }
    
    if (appliedFilters.value.language && appliedFilters.value.language !== 'all') {
      params.language = appliedFilters.value.language;
    }
    
    // Add range parameters whenever they narrow the full score scale
    if (appliedFilters.value.range[0] !== SCORE_MIN) {
      params.min_score = appliedFilters.value.range[0];
    }
    if (appliedFilters.value.range[1] !== SCORE_MAX) {
      params.max_score = appliedFilters.value.range[1];
    }

    // Either end stands alone: a start date on its own reads as "from then on".
    const startDate = startOfDayISO(appliedFilters.value.date_range.start);
    if (startDate) {
      params.start_date = startDate;
    }

    const endDate = endOfDayISO(appliedFilters.value.date_range.end);
    if (endDate) {
      params.end_date = endDate;
    }

    const response = await apiService.getClaims(params);
    claims.value = response;
  } catch (error) {
    console.error('Failed to load claims:', error);
    claims.value = {
      data: [],
      total: 0,
      page: 1,
      size: 20
    };
  } finally {
    loading.value = false;
  }
};

const applyFilters = () => {
  // Copy filter values to applied filters
  appliedFilters.value = { ...filters.value };
  claims.value.page = 1;
  loadClaims();
};

const clearFilters = () => {
  filters.value = {
    topic_id: null,
    text: [],
    range: defaultRange(),
    language: 'all',
    date_range: emptyDateRange()
  };
  appliedFilters.value = {
    topic_id: null,
    text: [],
    range: defaultRange(),
    language: 'all',
    date_range: emptyDateRange()
  };
  claims.value.page = 1;
  loadClaims();
};

const loadPage = (page: number) => {
  claims.value.page = page;
  loadClaims();
};

const goToVideo = (videoId: string) => {
  // Save current state before navigating to video detail
  saveListState({
    currentPage: claims.value.page,
    filters: filters.value,
    appliedFilters: appliedFilters.value
  });
  router.push(`/videos/${videoId}`);
};
</script>