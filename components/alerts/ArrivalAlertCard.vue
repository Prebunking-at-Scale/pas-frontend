<template>
  <div class="rounded-lg bg-gradient-to-r from-emerald-800 to-emerald-900 p-4 text-white shadow-sm">
    <div class="flex flex-wrap items-start justify-between gap-3">
      <div class="min-w-0">
        <h2 class="text-lg font-semibold text-white">
          {{ $t('alertRules.arrivals.title', { language: languageName(alert.language) }) }}
        </h2>
        <p class="text-xs text-white/80">{{ $t('alertRules.arrivals.createdBy') }}</p>
      </div>
      <label class="flex items-center gap-2 text-sm text-white">
        <Switch
          :model-value="alert.enabled"
          :disabled="saving"
          class="data-[state=checked]:bg-emerald-400 data-[state=unchecked]:bg-white/30"
          @update:model-value="save($event, chosen)"
        />
        {{ alert.enabled ? $t('alertRules.list.enabled') : $t('alertRules.list.disabled') }}
      </label>
    </div>

    <div class="mt-3 flex flex-wrap items-center gap-2">
      <label :for="selectId" class="text-sm text-white">{{ $t('alertRules.arrivals.language') }}</label>
      <div class="w-64 rounded-md bg-white text-gray-900">
        <OrganizationLanguageSelect
          :id="selectId"
          :model-value="alert.language"
          :disabled="saving"
          @update:model-value="pickLanguage"
        />
      </div>
    </div>

    <p class="mt-3 text-xs text-white/80">
      {{ alert.last_match_at
        ? $t('alertRules.list.lastMatch', { date: formatDate(alert.last_match_at, locale) })
        : $t('alertRules.list.neverMatched') }}
    </p>
  </div>
</template>

<script setup lang="ts">
// The ready-made alert "Narratives arriving in [language]" (docs/alerts.md), at the top
// of the alerts panel: on or off and its language, per person. Not editable otherwise.
import { Switch } from '~/components/ui/switch'
import OrganizationLanguageSelect from '~/components/OrganizationLanguageSelect.vue'
import { alertsService } from '~/services/alerts'
import { formatDate } from '~/utils/date'
import { getLanguageName } from '~/utils/languageMapping'
import type { ArrivalAlert } from '~/utils/alertRules'

const alert = defineModel<ArrivalAlert>({ required: true })

const { locale } = useI18n()
const selectId = useId()
const saving = ref(false)

const languageName = (code: string) => getLanguageName(code, locale.value as 'en' | 'es' | 'fr' | 'de')

/** What to send as its language: null while it is the organisation's. */
const chosen = computed(() => (alert.value.follows_organisation ? null : alert.value.language))

const save = async (enabled: boolean, language: string | null) => {
  saving.value = true
  try {
    alert.value = await alertsService.saveArrival(enabled, language)
  } catch (error) {
    console.error('Failed to save the arrivals alert:', error)
  } finally {
    saving.value = false
  }
}

const pickLanguage = (language: string) => {
  if (language === alert.value.language) return
  save(alert.value.enabled, language === alert.value.organisation_language ? null : language)
}
</script>
