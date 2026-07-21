<template>
  <div class="settings-page" :class="{ 'theme-dark': isDarkTheme }">
    <!-- 重启提示 -->
    <a-alert
      v-if="showRestartTip"
      class="restart-alert"
      type="warning"
      showIcon
      closable
      @close="showRestartTip = false"
    >
      <template slot="message">
        <span>{{ $t('settings.restartRequired') }}</span>
        <a-button size="small" type="link" @click="copyRestartCommand">
          {{ $t('settings.copyRestartCmd') }}
        </a-button>
      </template>
    </a-alert>

    <div class="settings-header">
      <h2 class="page-title">
        <a-icon type="setting" />
        <span>{{ $t('settings.title') }}</span>
      </h2>
      <p class="page-desc">{{ $t('settings.description') }}</p>
    </div>

    <a-spin :spinning="loading">
      <div class="settings-layout">
        <!-- 左侧分组导航 -->
        <aside class="settings-nav">
          <div class="settings-search">
            <a-input
              v-model="searchKeyword"
              :placeholder="searchPlaceholder"
              allowClear
            >
              <a-icon slot="prefix" type="search" />
            </a-input>
          </div>
          <a-menu
            mode="inline"
            :selected-keys="[activeGroupKey]"
            class="settings-menu"
            @click="onMenuClick"
          >
            <a-menu-item
              v-for="(group, groupKey) in sortedSchema"
              :key="groupKey"
            >
              <a-icon :type="group.icon || getGroupIcon(groupKey)" />
              <span>{{ getGroupTitle(groupKey, group.title) }}</span>
            </a-menu-item>
          </a-menu>
        </aside>

        <!-- 右侧详情区 -->
        <section class="settings-detail">
          <!-- 搜索模式：摊平展示所有命中项 -->
          <div v-if="searchKeyword.trim()" class="settings-detail-inner">
            <div class="detail-header">
              <a-icon type="search" class="detail-icon" />
              <h3 class="detail-title">
                {{ searchResultsTitle }}
              </h3>
            </div>
            <a-empty
              v-if="searchResults.length === 0"
              :description="emptySearchLabel"
              style="margin-top: 48px;"
            />
            <a-form v-else :form="form" layout="vertical" class="settings-form">
              <a-row :gutter="24">
                <a-col
                  v-for="entry in searchResults"
                  :key="entry.item.key"
                  :xs="24"
                  :sm="24"
                  :md="12"
                  :lg="12"
                >
                  <div class="search-result-group-tag">
                    <a-icon :type="getGroupIcon(entry.groupKey)" />
                    {{ getGroupTitle(entry.groupKey, entry.groupTitle) }}
                  </div>
                  <a-form-item>
                    <template slot="label">
                      <span class="form-label-with-tooltip">
                        <span class="label-text">{{ getItemLabel(entry.groupKey, entry.item) }}</span>
                        <a-tooltip v-if="entry.item.description" placement="top">
                          <template slot="title">
                            {{ getItemDescription(entry.groupKey, entry.item) }}
                          </template>
                          <a-icon type="question-circle" class="help-icon" />
                        </a-tooltip>
                        <a
                          v-if="entry.item.link"
                          :href="entry.item.link"
                          target="_blank"
                          rel="noopener noreferrer"
                          class="api-link"
                          @click.stop
                        >
                          <a-icon type="link" />
                          {{ getLinkText(entry.item.link_text) }}
                        </a>
                      </span>
                    </template>
                    <template v-if="entry.item.type === 'text'">
                      <a-input
                        v-decorator="[entry.item.key, { initialValue: getFieldValue(entry.groupKey, entry.item.key) }]"
                        :placeholder="entry.item.default ? `${$t('settings.default')}: ${entry.item.default}` : ''"
                        :disabled="isReadOnlySetting(entry.groupKey, entry.item)"
                        allowClear
                      />
                    </template>
                    <template v-else-if="entry.item.type === 'password'">
                      <div class="password-field">
                        <a-input
                          v-decorator="[entry.item.key, { initialValue: getFieldValue(entry.groupKey, entry.item.key) }]"
                          :type="passwordVisible[entry.item.key] ? 'text' : 'password'"
                          :placeholder="$t('settings.inputApiKey')"
                          :disabled="isReadOnlySetting(entry.groupKey, entry.item)"
                          allowClear
                        >
                          <a-icon
                            slot="suffix"
                            :type="passwordVisible[entry.item.key] ? 'eye' : 'eye-invisible'"
                            @click="togglePasswordVisible(entry.item.key)"
                            style="cursor: pointer"
                          />
                        </a-input>
                      </div>
                    </template>
                    <template v-else-if="entry.item.type === 'number'">
                      <a-input-number
                        v-decorator="[entry.item.key, { initialValue: getNumberValue(entry.groupKey, entry.item.key, entry.item.default) }]"
                        :placeholder="entry.item.default ? `${$t('settings.default')}: ${entry.item.default}` : ''"
                        :disabled="isReadOnlySetting(entry.groupKey, entry.item)"
                        style="width: 100%"
                      />
                    </template>
                    <template v-else-if="entry.item.type === 'boolean'">
                      <a-switch
                        v-decorator="[entry.item.key, { valuePropName: 'checked', initialValue: getBoolValue(entry.groupKey, entry.item.key, entry.item.default) }]"
                        :disabled="isReadOnlySetting(entry.groupKey, entry.item)"
                      />
                    </template>
                    <template v-else-if="entry.item.type === 'select'">
                      <a-select
                        v-decorator="[entry.item.key, { initialValue: getSelectInitialValue(entry.groupKey, entry.item) }]"
                        :placeholder="entry.item.default ? `${$t('settings.default')}: ${entry.item.default}` : $t('settings.pleaseSelect')"
                        :disabled="isReadOnlySetting(entry.groupKey, entry.item)"
                      >
                        <a-select-option
                          v-for="opt in getSelectOptions(entry.item)"
                          :key="opt.value"
                          :value="opt.value"
                        >
                          {{ opt.label }}
                        </a-select-option>
                      </a-select>
                    </template>
                    <div class="field-default" v-if="shouldShowFieldDefault(entry.groupKey, entry.item)">
                      {{ $t('settings.default') }}: {{ entry.item.default }}
                    </div>
                  </a-form-item>
                </a-col>
              </a-row>
            </a-form>
          </div>

          <!-- 正常模式：只显示当前选中分组 -->
          <div v-else-if="currentGroup" class="settings-detail-inner">
            <div class="detail-header">
              <a-icon :type="currentGroup.icon || getGroupIcon(activeGroupKey)" class="detail-icon" />
              <h3 class="detail-title">
                {{ getGroupTitle(activeGroupKey, currentGroup.title) }}
              </h3>
            </div>

            <a-form :form="form" layout="vertical" class="settings-form">
              <div v-if="activeGroupKey === 'ai'" class="ai-settings-panel">
                <div class="ai-runtime-panel">
                  <div class="ai-runtime-header">
                    <div>
                      <h4>
                        <a-icon type="api" />
                        {{ tOr('settings.aiApi.title', 'ai-api runtime') }}
                      </h4>
                      <p>{{ tOr('settings.aiApi.subtitle', 'Auth Center user identity resolves the ai-api runtime on the server.') }}</p>
                    </div>
                    <div class="ai-runtime-actions">
                      <a-tag :color="isAiApiProvider ? 'green' : 'orange'">
                        {{ currentLlmProviderLabel }}
                      </a-tag>
                      <a-button size="small" ghost type="primary" :loading="aiRuntimeLoading" @click="loadAiRuntimeStatus">
                        <a-icon type="sync" />
                        {{ tOr('settings.aiApi.refreshRuntime', 'Refresh') }}
                      </a-button>
                    </div>
                  </div>
                  <a-row :gutter="[16, 16]" class="ai-runtime-metrics">
                    <a-col :xs="24" :sm="12" :md="6">
                      <a-statistic
                        :title="tOr('settings.aiApi.authCenter', 'Auth Center')"
                        :value="aiAuthCenterStatusLabel"
                      />
                    </a-col>
                    <a-col :xs="24" :sm="12" :md="6">
                      <a-statistic
                        :title="tOr('settings.aiApi.runtime', 'Runtime')"
                        :value="aiRuntimeStatusLabel"
                        :value-style="{ color: aiRuntimeStatusColor === 'green' ? '#237804' : '#d46b08' }"
                      />
                    </a-col>
                    <a-col :xs="24" :sm="12" :md="6">
                      <a-statistic
                        :title="tOr('settings.aiApi.defaultModel', 'Default model')"
                        :value="aiRuntimeDefaultModel"
                      />
                    </a-col>
                    <a-col :xs="24" :sm="12" :md="6">
                      <a-statistic
                        :title="tOr('settings.aiApi.availableModels', 'Models')"
                        :value="aiRuntimeModelList.length"
                      />
                    </a-col>
                  </a-row>
                  <div v-if="aiRuntimeModelList.length" class="ai-model-list">
                    <span>{{ tOr('settings.aiApi.availableModels', 'Models') }}</span>
                    <a-tag
                      v-for="model in aiRuntimeModelList.slice(0, 6)"
                      :key="model"
                      color="blue"
                    >
                      {{ model }}
                    </a-tag>
                    <a-tag v-if="aiRuntimeModelList.length > 6">
                      +{{ aiRuntimeModelList.length - 6 }}
                    </a-tag>
                  </div>
                </div>

                <a-alert
                  v-if="!isAiApiProvider"
                  class="ai-provider-alert"
                  type="warning"
                  show-icon
                  :message="tOr('settings.aiApi.providerMismatchTitle', 'LLM provider is not ai-api')"
                  :description="tOr('settings.aiApi.providerMismatchDesc', 'QuantDinger should use ai-api so Auth Center can resolve per-user runtime access.')"
                />

                <a-alert
                  v-if="aiRuntimeError"
                  class="ai-provider-alert"
                  type="warning"
                  show-icon
                  :message="tOr('settings.aiApi.runtimeErrorTitle', 'ai-api runtime check failed')"
                  :description="aiRuntimeError"
                />

                <section
                  v-for="section in aiSections"
                  :key="section.key"
                  class="ai-settings-section"
                >
                  <div class="ai-section-header">
                    <div>
                      <h4>{{ section.title }}</h4>
                      <p v-if="section.description">{{ section.description }}</p>
                    </div>
                    <a-tag v-if="section.badge" :color="section.badgeColor || 'blue'">
                      {{ section.badge }}
                    </a-tag>
                  </div>

                  <a-row :gutter="24">
                    <a-col
                      v-for="item in section.items"
                      :key="item.key"
                      :xs="24"
                      :sm="24"
                      :md="getAiItemColSpan(item)"
                      :lg="getAiItemColSpan(item)"
                    >
                      <a-form-item>
                        <template slot="label">
                          <span class="form-label-with-tooltip">
                            <span class="label-text">{{ getItemLabel(activeGroupKey, item) }}</span>
                            <a-tooltip v-if="item.description" placement="top">
                              <template slot="title">
                                {{ getItemDescription(activeGroupKey, item) }}
                              </template>
                              <a-icon type="question-circle" class="help-icon" />
                            </a-tooltip>
                            <a
                              v-if="item.link"
                              :href="item.link"
                              target="_blank"
                              rel="noopener noreferrer"
                              class="api-link"
                              @click.stop
                            >
                              <a-icon type="link" />
                              {{ getLinkText(item.link_text) }}
                            </a>
                          </span>
                        </template>
                        <template v-if="item.type === 'text'">
                          <a-input
                            v-decorator="[item.key, { initialValue: getFieldValue(activeGroupKey, item.key) }]"
                            :placeholder="item.default ? `${$t('settings.default')}: ${item.default}` : ''"
                            :disabled="isAiRuntimeReadOnly(item)"
                            allowClear
                          />
                        </template>
                        <template v-else-if="item.type === 'password'">
                          <div class="password-field">
                            <a-input
                              v-decorator="[item.key, { initialValue: getFieldValue(activeGroupKey, item.key) }]"
                              :type="passwordVisible[item.key] ? 'text' : 'password'"
                              :placeholder="$t('settings.inputApiKey')"
                              :disabled="isAiRuntimeReadOnly(item)"
                              allowClear
                            >
                              <a-icon
                                slot="suffix"
                                :type="passwordVisible[item.key] ? 'eye' : 'eye-invisible'"
                                @click="togglePasswordVisible(item.key)"
                                style="cursor: pointer"
                              />
                            </a-input>
                          </div>
                        </template>
                        <template v-else-if="item.type === 'number'">
                          <a-input-number
                            v-decorator="[item.key, { initialValue: getNumberValue(activeGroupKey, item.key, item.default) }]"
                            :placeholder="item.default ? `${$t('settings.default')}: ${item.default}` : ''"
                            :disabled="isAiRuntimeReadOnly(item)"
                            style="width: 100%"
                          />
                        </template>
                        <template v-else-if="item.type === 'boolean'">
                          <a-switch
                            v-decorator="[item.key, { valuePropName: 'checked', initialValue: getBoolValue(activeGroupKey, item.key, item.default) }]"
                            :disabled="isAiRuntimeReadOnly(item)"
                          />
                        </template>
                        <template v-else-if="item.type === 'select'">
                          <a-select
                            v-decorator="[item.key, { initialValue: getSelectInitialValue(activeGroupKey, item) }]"
                            :placeholder="item.default ? `${$t('settings.default')}: ${item.default}` : $t('settings.pleaseSelect')"
                            :disabled="isAiRuntimeReadOnly(item)"
                            @change="onSelectFieldChange(item, $event)"
                          >
                            <a-select-option
                              v-for="opt in getSelectOptions(item)"
                              :key="opt.value"
                              :value="opt.value"
                            >
                              {{ opt.label }}
                            </a-select-option>
                          </a-select>
                        </template>
                        <div class="field-default" v-if="shouldShowFieldDefault(activeGroupKey, item)">
                          {{ $t('settings.default') }}: {{ item.default }}
                        </div>
                      </a-form-item>
                    </a-col>
                  </a-row>
                </section>
              </div>

              <a-row v-else :gutter="24">
                <a-col
                  :xs="24"
                  :sm="24"
                  :md="12"
                  :lg="12"
                  v-for="item in currentGroup.items"
                  :key="item.key"
                >
                  <a-form-item>
                    <template slot="label">
                      <span class="form-label-with-tooltip">
                        <span class="label-text">{{ getItemLabel(activeGroupKey, item) }}</span>
                        <a-tooltip v-if="item.description" placement="top">
                          <template slot="title">
                            {{ getItemDescription(activeGroupKey, item) }}
                          </template>
                          <a-icon type="question-circle" class="help-icon" />
                        </a-tooltip>
                        <a
                          v-if="item.link"
                          :href="item.link"
                          target="_blank"
                          rel="noopener noreferrer"
                          class="api-link"
                          @click.stop
                        >
                          <a-icon type="link" />
                          {{ getLinkText(item.link_text) }}
                        </a>
                      </span>
                    </template>
                    <template v-if="item.type === 'text'">
                      <a-input
                        v-decorator="[item.key, { initialValue: getFieldValue(activeGroupKey, item.key) }]"
                        :placeholder="item.default ? `${$t('settings.default')}: ${item.default}` : ''"
                        allowClear
                      />
                    </template>
                    <template v-else-if="item.type === 'password'">
                      <div class="password-field">
                        <a-input
                          v-decorator="[item.key, { initialValue: getFieldValue(activeGroupKey, item.key) }]"
                          :type="passwordVisible[item.key] ? 'text' : 'password'"
                          :placeholder="$t('settings.inputApiKey')"
                          allowClear
                        >
                          <a-icon
                            slot="suffix"
                            :type="passwordVisible[item.key] ? 'eye' : 'eye-invisible'"
                            @click="togglePasswordVisible(item.key)"
                            style="cursor: pointer"
                          />
                        </a-input>
                      </div>
                    </template>
                    <template v-else-if="item.type === 'number'">
                      <a-input-number
                        v-decorator="[item.key, { initialValue: getNumberValue(activeGroupKey, item.key, item.default) }]"
                        :placeholder="item.default ? `${$t('settings.default')}: ${item.default}` : ''"
                        style="width: 100%"
                      />
                    </template>
                    <template v-else-if="item.type === 'boolean'">
                      <a-switch
                        v-decorator="[item.key, { valuePropName: 'checked', initialValue: getBoolValue(activeGroupKey, item.key, item.default) }]"
                      />
                    </template>
                    <template v-else-if="item.type === 'select'">
                      <a-select
                        v-decorator="[item.key, { initialValue: getSelectInitialValue(activeGroupKey, item) }]"
                        :placeholder="item.default ? `${$t('settings.default')}: ${item.default}` : $t('settings.pleaseSelect')"
                      >
                        <a-select-option
                          v-for="opt in getSelectOptions(item)"
                          :key="opt.value"
                          :value="opt.value"
                        >
                          {{ opt.label }}
                        </a-select-option>
                      </a-select>
                    </template>
                    <div class="field-default" v-if="shouldShowFieldDefault(activeGroupKey, item)">
                      {{ $t('settings.default') }}: {{ item.default }}
                    </div>
                  </a-form-item>
                </a-col>
              </a-row>
            </a-form>

            <!-- Brand group footer: commercial license notice. Shown only
                 under "Brand & Identity" so it's visible right where an
                 operator sets up their fork. Single official email channel
                 to avoid impersonation risk via informal IM handles. -->
            <div v-if="activeGroupKey === 'brand'" class="commercial-license-notice">
              <a-alert
                type="warning"
                show-icon
                :message="$t('settings.commercialLicense.title')"
              >
                <div slot="description" class="license-body">
                  <p>{{ $t('settings.commercialLicense.body') }}</p>
                  <p class="license-contact">
                    <span class="contact-label">{{ $t('settings.commercialLicense.contactLabel') }}:</span>
                    <a href="mailto:support@quantdinger.com" class="contact-link">
                      <a-icon type="mail" /> support@quantdinger.com
                    </a>
                  </p>
                </div>
              </a-alert>
            </div>
          </div>
        </section>
      </div>
    </a-spin>

    <div class="settings-footer">
      <a-button @click="handleReset" :disabled="saving">
        <a-icon type="undo" />
        {{ $t('settings.reset') }}
      </a-button>
      <a-button type="primary" @click="handleSave" :loading="saving">
        <a-icon type="save" />
        {{ $t('settings.save') }}
      </a-button>
    </div>
  </div>
</template>

<script>
import { getSettingsSchema, getSettingsValues, saveSettings, getAiRuntimeStatus } from '@/api/settings'
import { baseMixin } from '@/store/app-mixin'

export default {
  name: 'Settings',
  mixins: [baseMixin],
  data () {
    return {
      loading: false,
      saving: false,
      schema: {},
      values: {},
      // The vertically-listed group currently selected in the left nav.
      // Defaults to the first group in ``sortedSchema`` once data arrives.
      activeGroupKey: '',
      // Free-text search across every group / item. Non-empty value switches
      // the right-side detail pane into "search results" mode.
      searchKeyword: '',
      passwordVisible: {},
      showRestartTip: false,
      selectedLlmProvider: 'ai_api',
      aiRuntimeLoading: false,
      aiRuntimeLoaded: false,
      aiRuntime: null,
      aiRuntimeError: ''
    }
  },
  computed: {
    isDarkTheme () {
      return this.navTheme === 'dark' || this.navTheme === 'realdark'
    },
    // 按 order 排序的 schema
    sortedSchema () {
      const entries = Object.entries(this.schema)
      entries.sort((a, b) => {
        const orderA = a[1].order || 999
        const orderB = b[1].order || 999
        return orderA - orderB
      })
      const sorted = {}
      for (const [key, value] of entries) {
        sorted[key] = value
      }
      return sorted
    },
    // Currently selected group object (right-side detail content).
    currentGroup () {
      return this.sortedSchema[this.activeGroupKey] || null
    },
    // Flattened, filtered search hits. Match is case-insensitive against the
    // localized label, the localized description and the raw ENV key, so
    // operators can search by either UI text or .env name.
    searchResults () {
      const kw = this.searchKeyword.trim().toLowerCase()
      if (!kw) return []
      const out = []
      for (const [groupKey, group] of Object.entries(this.sortedSchema)) {
        for (const item of (group.items || [])) {
          if (groupKey === 'ai' && !this.shouldShowAiItem(item)) {
            continue
          }
          const label = (this.getItemLabel(groupKey, item) || '').toLowerCase()
          const desc = (this.getItemDescription(groupKey, item) || '').toLowerCase()
          const key = (item.key || '').toLowerCase()
          if (label.includes(kw) || desc.includes(kw) || key.includes(kw)) {
            out.push({ groupKey, groupTitle: group.title, item })
          }
        }
      }
      return out
    },
    // Localized strings — $t returns the key itself when missing, so we
    // detect that explicitly to fall back to English.
    searchPlaceholder () {
      const k = 'settings.search.placeholder'
      const t = this.$t(k)
      return (t && t !== k) ? t : 'Search settings…'
    },
    searchResultsTitle () {
      const k = 'settings.search.results'
      const t = this.$t(k)
      const tpl = (t && t !== k) ? t : 'Search results ({count})'
      return tpl.replace('{count}', String(this.searchResults.length))
    },
    emptySearchLabel () {
      const k = 'settings.search.empty'
      const t = this.$t(k)
      return (t && t !== k) ? t : 'No matching settings'
    },
    aiItems () {
      return (this.currentGroup && Array.isArray(this.currentGroup.items)) ? this.currentGroup.items : []
    },
    currentLlmProvider () {
      return this.selectedLlmProvider || this.getFieldValue('ai', 'LLM_PROVIDER') || 'ai_api'
    },
    currentLlmProviderLabel () {
      const providerItem = this.aiItems.find(item => item.key === 'LLM_PROVIDER')
      const option = this.getSelectOptions(providerItem).find(opt => opt.value === this.currentLlmProvider)
      return option ? option.label : this.currentLlmProvider
    },
    isAiApiProvider () {
      return this.currentLlmProvider === 'ai_api'
    },
    aiRuntimeModelList () {
      const models = this.aiRuntime && Array.isArray(this.aiRuntime.models) ? this.aiRuntime.models : []
      return models.map(model => this.normalizeModelName(model)).filter(Boolean)
    },
    aiRuntimeDefaultModel () {
      const runtimeDefault = this.aiRuntime && this.aiRuntime.defaultModel ? this.normalizeModelName(this.aiRuntime.defaultModel) : ''
      return runtimeDefault || this.getFieldValue('ai', 'AI_API_MODEL') || '-'
    },
    aiRuntimeStatusLabel () {
      if (this.aiRuntimeLoading) {
        return this.tOr('settings.aiApi.runtimeChecking', 'Checking')
      }
      if (this.aiRuntime && this.aiRuntime.ok !== false && !this.aiRuntimeError) {
        return this.tOr('settings.aiApi.runtimeReady', 'Ready')
      }
      if (this.aiRuntimeLoaded || this.aiRuntimeError) {
        return this.tOr('settings.aiApi.runtimeUnavailable', 'Unavailable')
      }
      return this.tOr('settings.aiApi.runtimeNotLoaded', 'Not checked')
    },
    aiRuntimeStatusColor () {
      if (this.aiRuntime && this.aiRuntime.ok !== false && !this.aiRuntimeError) return 'green'
      if (this.aiRuntimeLoaded || this.aiRuntimeError) return 'orange'
      return 'blue'
    },
    aiAuthCenterStatusLabel () {
      return this.tOr('settings.aiApi.authCenterRequired', 'Required')
    },
    aiSections () {
      const runtimeKeys = ['LLM_PROVIDER', 'NEW_API_BASE_URL', 'AI_API_MODEL', 'AI_API_TIMEOUT']
      const runtimeItems = this.aiItems.filter(item => runtimeKeys.includes(item.key))
      const commonItems = this.aiItems.filter(item => {
        if (runtimeKeys.includes(item.key) || item.group || this.isSearchSetting(item)) return false
        return true
      })
      const searchItems = this.aiItems.filter(item => this.isSearchSetting(item))
      return [
        {
          key: 'runtime',
          title: this.tOr('settings.aiApi.runtimeSection', 'ai-api runtime'),
          description: this.tOr('settings.aiApi.runtimeSectionDesc', 'Server-side ai-api endpoint and optional model override.'),
          badge: this.currentLlmProviderLabel,
          badgeColor: 'geekblue',
          items: runtimeItems
        },
        {
          key: 'common',
          title: this.tOr('settings.aiApi.behaviorSection', 'AI behavior'),
          description: this.tOr('settings.aiApi.behaviorSectionDesc', 'Shared model behavior for analysis, code generation, and review.'),
          items: commonItems
        },
        {
          key: 'search',
          title: this.tOr('settings.aiApi.searchSection', 'News and web search'),
          description: this.tOr('settings.aiApi.searchSectionDesc', 'Optional search services used to enrich AI analysis.'),
          items: searchItems
        }
      ].filter(section => section.items.length > 0)
    }
  },
  beforeCreate () {
    this.form = this.$form.createForm(this)
  },
  mounted () {
    this.loadSettings()
  },
  methods: {
    // Left-nav click: switch the currently displayed group.  Clearing the
    // search keyword on group change matches user intent ("I navigated, I'm
    // not in search-mode anymore").
    onMenuClick ({ key }) {
      this.activeGroupKey = key
      this.searchKeyword = ''
      if (key === 'ai' && !this.aiRuntimeLoaded) {
        this.loadAiRuntimeStatus().catch(() => {})
      }
    },
    tOr (key, fallback) {
      const text = this.$t(key)
      return text && text !== key ? text : fallback
    },
    isSearchSetting (item) {
      const key = item && item.key ? item.key : ''
      return key.startsWith('SEARCH_') ||
        key === 'TAVILY_API_KEYS' ||
        key === 'SERPAPI_KEYS'
    },
    shouldShowAiItem (item) {
      if (!item || !item.key) return false
      const runtimeKeys = ['LLM_PROVIDER', 'NEW_API_BASE_URL', 'AI_API_MODEL', 'AI_API_TIMEOUT']
      if (runtimeKeys.includes(item.key)) return true
      if (this.isSearchSetting(item)) return true
      return !item.group
    },
    isAiRuntimeReadOnly (item) {
      return !!item && ['LLM_PROVIDER', 'NEW_API_BASE_URL'].includes(item.key)
    },
    isReadOnlySetting (groupKey, item) {
      return groupKey === 'ai' && this.isAiRuntimeReadOnly(item)
    },
    getAiItemColSpan (item) {
      return item && ['LLM_PROVIDER', 'NEW_API_BASE_URL'].includes(item.key) ? 24 : 12
    },
    getSelectInitialValue (groupKey, item) {
      if (groupKey === 'ai' && item && item.key === 'LLM_PROVIDER') {
        return this.getFieldValue('ai', 'LLM_PROVIDER') || 'ai_api'
      }
      return item ? (this.getFieldValue(groupKey, item.key) || item.default) : ''
    },
    shouldShowFieldDefault (groupKey, item) {
      if (!item || !item.default || item.type === 'boolean' || item.type === 'password') {
        return false
      }
      return !(groupKey === 'ai' && item.key === 'LLM_PROVIDER')
    },
    normalizeModelName (model) {
      if (model === null || model === undefined) return ''
      if (typeof model === 'string') return model
      if (typeof model === 'object') {
        return String(model.id || model.name || model.model || model.value || '').trim()
      }
      return String(model)
    },
    onSelectFieldChange (item, value) {
      if (item && item.key === 'LLM_PROVIDER') {
        this.selectedLlmProvider = value || 'ai_api'
        if (this.selectedLlmProvider === 'ai_api' && !this.aiRuntimeLoaded) {
          this.loadAiRuntimeStatus().catch(() => {})
        }
      }
    },
    // 兼容后端 schema options 两种格式：
    // - string[]: ['openrouter','openai', ...]
    // - {value,label}[]: [{value:'openrouter',label:'OpenRouter'}, ...]
    getSelectOptions (item) {
      const options = item && Array.isArray(item.options) ? item.options : []
      const arr = options
      return arr.map(opt => {
        const optObj = (opt && typeof opt === 'object')
          ? { value: opt.value != null ? String(opt.value) : '', label: opt.label != null ? String(opt.label) : String(opt.value || '') }
          : { value: String(opt), label: String(opt) }
        // Try i18n first: settings.option.<ITEM_KEY>.<value>
        const i18nKey = item && item.key ? `settings.option.${item.key}.${optObj.value}` : ''
        if (i18nKey) {
          const translated = this.$t(i18nKey)
          if (translated && translated !== i18nKey) {
            optObj.label = translated
          }
        }
        if (opt && typeof opt === 'object') {
          return optObj
        }
        return optObj
      }).filter(o => o.value !== '')
    },
    async loadSettings () {
      this.loading = true
      try {
        const [schemaRes, valuesRes] = await Promise.all([
          getSettingsSchema(),
          getSettingsValues()
        ])

        if (schemaRes.code === 1) {
          this.schema = schemaRes.data
        }

        if (valuesRes.code === 1) {
          this.values = valuesRes.data
          this.selectedLlmProvider = (this.values.ai && this.values.ai.LLM_PROVIDER) || 'ai_api'
        }

        // After a fresh load: if no group has been picked yet (first mount)
        // or the previously active key disappeared, fall back to the first
        // group in display order.  This avoids a blank right pane.
        const keys = Object.keys(this.sortedSchema)
        if (keys.length && (!this.activeGroupKey || !keys.includes(this.activeGroupKey))) {
          this.activeGroupKey = keys[0]
        }
        if (this.activeGroupKey === 'ai') {
          this.loadAiRuntimeStatus().catch(() => {})
        }
      } catch (error) {
        this.$message.error(this.$t('settings.loadFailed'))
      } finally {
        this.loading = false
      }
    },

    async loadAiRuntimeStatus () {
      this.aiRuntimeLoading = true
      this.aiRuntimeError = ''
      try {
        const res = await getAiRuntimeStatus()
        if (res.code === 1 && res.data) {
          this.aiRuntime = res.data
          this.aiRuntimeError = ''
        } else {
          this.aiRuntime = res.data || null
          this.aiRuntimeError = res.msg || this.tOr('settings.aiApi.runtimeError', 'Runtime status unavailable')
        }
      } catch (error) {
        this.aiRuntime = null
        this.aiRuntimeError = (error && (error.backendMessage || error.message)) ||
          this.tOr('settings.aiApi.runtimeError', 'Runtime status unavailable')
      } finally {
        this.aiRuntimeLoaded = true
        this.aiRuntimeLoading = false
      }
    },

    getGroupIcon (groupKey) {
      const icons = {
        brand: 'crown',
        contact: 'customer-service',
        social: 'team',
        legal: 'safety-certificate',
        auth: 'lock',
        email: 'mail',
        sms: 'phone',
        network: 'global',
        app: 'appstore',
        ai: 'robot',
        trading: 'stock',
        data_source: 'database',
        search: 'search',
        agent: 'experiment',
        security: 'safety',
        billing: 'dollar'
      }
      return icons[groupKey] || 'setting'
    },

    getGroupTitle (groupKey, defaultTitle) {
      const key = `settings.group.${groupKey}`
      const translated = this.$t(key)
      return translated !== key ? translated : defaultTitle
    },

    getItemLabel (groupKey, item) {
      const key = `settings.field.${item.key}`
      const translated = this.$t(key)
      return translated !== key ? translated : item.label
    },

    getItemDescription (groupKey, item) {
      // 先尝试从多语言获取描述
      const key = `settings.desc.${item.key}`
      const translated = this.$t(key)
      if (translated !== key) {
        return translated
      }
      // 回退到后端返回的描述
      return item.description || ''
    },

    getLinkText (linkText) {
      if (!linkText) return this.$t('settings.getApi')
      // 如果是翻译键（以 settings.link. 开头），则翻译
      if (linkText.startsWith('settings.link.')) {
        const translated = this.$t(linkText)
        return translated !== linkText ? translated : linkText
      }
      return linkText
    },

    getFieldValue (groupKey, key) {
      const groupValues = this.values[groupKey] || {}
      return groupValues[key] || ''
    },

    togglePasswordVisible (key) {
      this.$set(this.passwordVisible, key, !this.passwordVisible[key])
    },

    getNumberValue (groupKey, key, defaultVal) {
      const val = this.getFieldValue(groupKey, key)
      if (val === '' || val === null || val === undefined) {
        return defaultVal ? parseFloat(defaultVal) : null
      }
      return parseFloat(val)
    },

    getBoolValue (groupKey, key, defaultVal) {
      const val = this.getFieldValue(groupKey, key)
      if (val === '' || val === null || val === undefined) {
        return defaultVal === 'True' || defaultVal === 'true' || defaultVal === true
      }
      return val === 'True' || val === 'true' || val === true
    },

    handleReset () {
      this.form.resetFields()
      this.loadSettings()
    },

    copyRestartCommand () {
      const cmd = 'cd backend_api_python && py run.py'
      navigator.clipboard.writeText(cmd).then(() => {
        this.$message.success(this.$t('settings.copySuccess'))
      }).catch(() => {
        this.$message.error(this.$t('settings.copyFailed'))
      })
    },

    async handleSave () {
      this.form.validateFields(async (err, formValues) => {
        if (err) {
          return
        }

        this.saving = true
        try {
          // 按组整理数据
          const data = {}
          for (const groupKey of Object.keys(this.schema)) {
            data[groupKey] = {}
            const group = this.schema[groupKey]
            for (const item of group.items) {
              if (item.key in formValues) {
                let value = formValues[item.key]
                // 布尔值转字符串
                if (item.type === 'boolean') {
                  value = value ? 'True' : 'False'
                }
                data[groupKey][item.key] = value
              }
            }
          }

          const res = await saveSettings(data)
          if (res.code === 1) {
            this.$message.success(res.msg || this.$t('settings.saveSuccess'))
            if (res.data && res.data.requires_restart) {
              this.showRestartTip = true
            }
            this.loadSettings()
            // Brand / contact / social / legal live under the same .env. Refresh
            // the global brand store so logo / footer / version label reflect
            // the change without a hard reload.
            this.$store.dispatch('LoadBrandConfig', { force: true }).catch(() => {})
          } else {
            this.$message.error(res.msg || this.$t('settings.saveFailed'))
          }
        } catch (error) {
          this.$message.error(this.$t('settings.saveFailed') + ': ' + error.message)
        } finally {
          this.saving = false
        }
      })
    }
  }
}
</script>

<style lang="less" scoped>
@primary-color: #1890ff;
@success-color: #52c41a;
@border-radius: 12px;
@card-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);

.settings-page {
  padding: 24px;
  min-height: calc(100vh - 120px);
  background: linear-gradient(180deg, #f8fafc 0%, #f1f5f9 100%);

  .restart-alert {
    margin-bottom: 16px;
    border-radius: 8px;
  }

  .settings-header {
    margin-bottom: 24px;

    .page-title {
      font-size: 24px;
      font-weight: 700;
      margin: 0 0 8px 0;
      color: #1e3a5f;
      display: flex;
      align-items: center;
      gap: 12px;

      .anticon {
        font-size: 28px;
        color: @primary-color;
      }
    }

    .page-desc {
      color: #64748b;
      font-size: 14px;
      margin: 0;
    }
  }

  .settings-layout {
    display: flex;
    gap: 20px;
    margin-bottom: 80px;
    align-items: flex-start;
  }

  .settings-nav {
    // Wide enough for the longest group label in any supported locale
    // (some Chinese / German / Russian group names ran over the previous
    // 240px and forced a horizontal scrollbar in the side rail).
    flex: 0 0 280px;
    position: sticky;
    top: 88px;
    background: #fff;
    border-radius: @border-radius;
    box-shadow: @card-shadow;
    padding: 16px 0;
    max-height: calc(100vh - 200px);
    // Allow vertical scroll for long lists, but never let the side rail
    // grow a horizontal scrollbar — overflow is handled by ellipsis on
    // the menu-item label instead.
    overflow-x: hidden;
    overflow-y: auto;

    .settings-search {
      padding: 0 16px 12px;

      /deep/ .ant-input-affix-wrapper {
        border-radius: 8px;
      }
    }

    .settings-menu {
      border: none;
      background: transparent;

      /deep/ .ant-menu-item {
        margin: 4px 8px;
        border-radius: 8px;
        height: 40px;
        line-height: 40px;
        padding-left: 16px !important;
        padding-right: 12px !important;
        color: #475569;
        font-weight: 500;
        // Ant Design's default for menu-item is to clip long labels,
        // which the browser turns into a horizontal scrollbar on the
        // parent. Force an ellipsis on the label span so overly long
        // group titles degrade gracefully without shifting layout.
        display: flex;
        align-items: center;

        .anticon {
          color: #94a3b8;
          flex: 0 0 auto;
        }

        > span:not(.anticon) {
          flex: 1 1 auto;
          min-width: 0;
          overflow: hidden;
          text-overflow: ellipsis;
          white-space: nowrap;
        }

        &:hover {
          background: rgba(24, 144, 255, 0.06);
          color: @primary-color;
          .anticon { color: @primary-color; }
        }

        &.ant-menu-item-selected {
          background: linear-gradient(135deg, rgba(24, 144, 255, 0.10), rgba(19, 194, 194, 0.08));
          color: @primary-color;
          font-weight: 600;
          .anticon { color: @primary-color; }

          &::after { display: none; }
        }
      }
    }
  }

  .settings-detail {
    flex: 1 1 auto;
    min-width: 0;
    background: #fff;
    border-radius: @border-radius;
    box-shadow: @card-shadow;
    padding: 24px;

    .settings-detail-inner {
      width: 100%;
    }

    .detail-header {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 20px;
      padding-bottom: 16px;
      border-bottom: 1px solid #f0f0f0;

      .detail-icon {
        font-size: 20px;
        color: @primary-color;
      }

      .detail-title {
        margin: 0;
        font-size: 18px;
        font-weight: 600;
        color: #1e3a5f;
      }
    }

    .search-result-group-tag {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      margin-bottom: 4px;
      padding: 2px 8px;
      background: rgba(24, 144, 255, 0.08);
      color: @primary-color;
      border-radius: 4px;
      font-size: 11px;
      font-weight: 500;

      .anticon {
        font-size: 11px;
      }
    }
  }

  // 商业授权提示（Brand 分组底部）
  .commercial-license-notice {
    margin-top: 24px;

    .license-body {
      margin-top: 4px;
      line-height: 1.7;
      color: #5c4a16;

      p {
        margin: 0 0 8px 0;
      }

      p:last-child {
        margin-bottom: 0;
      }
    }

    .license-contact {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      font-size: 13px;
    }

    .contact-label {
      font-weight: 600;
    }

    .contact-link {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      color: #1890ff;
      text-decoration: none;

      &:hover {
        color: #096dd9;
        text-decoration: underline;
      }
    }
  }

  .ai-settings-panel {
    .ai-runtime-panel {
      margin-bottom: 20px;
      padding: 18px;
      border: 1px solid #d9ecff;
      border-radius: 10px;
      background: linear-gradient(135deg, #f6fbff 0%, #f7fffe 100%);
    }

    .ai-runtime-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 16px;
      margin-bottom: 16px;

      h4 {
        margin: 0 0 4px;
        color: #1e3a5f;
        font-size: 16px;
        font-weight: 700;
        display: flex;
        align-items: center;
        gap: 8px;
      }

      p {
        margin: 0;
        color: #64748b;
        font-size: 12px;
        line-height: 1.6;
      }
    }

    .ai-runtime-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex: 0 0 auto;
    }

    .ai-runtime-metrics {
      /deep/ .ant-statistic-title {
        color: #64748b;
        font-size: 12px;
      }

      /deep/ .ant-statistic-content {
        max-width: 100%;
        color: #1e3a5f;
        font-size: 18px;
        overflow-wrap: anywhere;
        word-break: break-word;
      }
    }

    .ai-model-list {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 14px;
      color: #64748b;
      font-size: 12px;

      .ant-tag {
        max-width: 240px;
        margin-right: 0;
        overflow: hidden;
        text-overflow: ellipsis;
      }
    }

    .ai-provider-alert {
      margin-bottom: 20px;
      border-radius: 8px;
    }

    .ai-settings-section {
      margin-bottom: 22px;
      padding: 18px 18px 4px;
      border: 1px solid #e5e7eb;
      border-radius: 10px;
      background: #ffffff;

      &:last-child {
        margin-bottom: 0;
      }
    }

    .ai-section-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 16px;
      margin-bottom: 14px;
      padding-bottom: 12px;
      border-bottom: 1px solid #f1f5f9;

      h4 {
        margin: 0 0 4px;
        color: #1e3a5f;
        font-size: 15px;
        font-weight: 700;
      }

      p {
        margin: 0;
        color: #64748b;
        font-size: 12px;
        line-height: 1.6;
      }
    }
  }

  .settings-form {
    /deep/ .ant-form-item-label {
      padding-bottom: 4px;

      label {
        color: #475569;
        font-weight: 500;
      }

      .form-label-with-tooltip {
        display: flex;
        align-items: center;
        gap: 6px;
        flex-wrap: wrap;

        .label-text {
          color: #475569;
          font-weight: 500;
        }

        .help-icon {
          font-size: 14px;
          color: #94a3b8;
          cursor: help;
          transition: color 0.2s;

          &:hover {
            color: @primary-color;
          }
        }

        .api-link {
          font-size: 12px;
          font-weight: 400;
          color: @primary-color;
          text-decoration: none;
          display: inline-flex;
          align-items: center;
          gap: 4px;
          padding: 2px 8px;
          background: rgba(24, 144, 255, 0.08);
          border-radius: 4px;
          transition: all 0.2s;
          margin-left: 4px;

          &:hover {
            background: rgba(24, 144, 255, 0.15);
            color: darken(@primary-color, 10%);
          }

          .anticon {
            font-size: 11px;
          }
        }
      }
    }

    /deep/ .ant-input,
    /deep/ .ant-input-number,
    /deep/ .ant-select-selection {
      border-radius: 8px;
    }

    /deep/ .ant-input-number {
      width: 100%;
    }

    .password-field {
      .field-hint {
        margin-top: 4px;
        font-size: 12px;
        color: @success-color;
        display: flex;
        align-items: center;
        gap: 4px;
      }
    }

    .field-default {
      margin-top: 4px;
      font-size: 12px;
      color: #94a3b8;
    }
  }

  .settings-footer {
    position: fixed;
    bottom: 0;
    left: 208px;
    right: 0;
    padding: 16px 24px;
    background: #fff;
    box-shadow: 0 -4px 20px rgba(0, 0, 0, 0.08);
    display: flex;
    justify-content: flex-end;
    gap: 12px;
    z-index: 100;

    .ant-btn {
      min-width: 100px;
      height: 40px;
      border-radius: 8px;
      font-weight: 500;
    }
  }

  // 暗黑主题
  &.theme-dark {
    background: linear-gradient(180deg, #141414 0%, #1c1c1c 100%);

    .restart-alert {
      background: #1c1c1c;
      border-color: #b08800;
    }

    .commercial-license-notice {
      .license-body {
        color: #f0d97a;
      }
      .contact-link {
        color: #69c0ff;
        &:hover { color: #91d5ff; }
      }
    }

    .settings-header {
      .page-title {
        color: #e0e6ed;
      }

      .page-desc {
        color: #8b949e;
      }
    }

    .settings-nav {
      background: #1c1c1c;
      box-shadow: 0 4px 24px rgba(0, 0, 0, 0.25);

      /deep/ .ant-menu-item {
        color: #c9d1d9;
        .anticon { color: #8b949e; }

        &:hover {
          background: rgba(88, 166, 255, 0.12);
          color: #58a6ff;
          .anticon { color: #58a6ff; }
        }

        &.ant-menu-item-selected {
          background: linear-gradient(135deg, rgba(88, 166, 255, 0.18), rgba(19, 194, 194, 0.10));
          color: #58a6ff;
          .anticon { color: #58a6ff; }
        }
      }
    }

    .settings-detail {
      background: #1c1c1c;
      box-shadow: 0 4px 24px rgba(0, 0, 0, 0.25);

      .detail-header {
        border-bottom-color: rgba(255, 255, 255, 0.08);

        .detail-icon { color: #58a6ff; }
        .detail-title { color: #e0e6ed; }
      }

      .search-result-group-tag {
        background: rgba(88, 166, 255, 0.18);
        color: #58a6ff;
      }
    }

    .ai-settings-panel {
      .ai-runtime-panel {
        background: #161b22;
        border-color: rgba(88, 166, 255, 0.22);
      }

      .ai-runtime-header {
        h4 {
          color: #e0e6ed;
        }

        p {
          color: #8b949e;
        }
      }

      .ai-runtime-metrics {
        /deep/ .ant-statistic-title {
          color: #8b949e;
        }

        /deep/ .ant-statistic-content {
          color: #e0e6ed;
        }
      }

      .ai-model-list {
        color: #8b949e;
      }

      .ai-settings-section {
        background: #161b22;
        border-color: rgba(255, 255, 255, 0.08);
      }

      .ai-section-header {
        border-bottom-color: rgba(255, 255, 255, 0.08);

        h4 {
          color: #e0e6ed;
        }

        p {
          color: #8b949e;
        }
      }
    }

    .settings-form {
      /deep/ .ant-form-item-label {
        label {
          color: #c9d1d9;
        }

        .form-label-with-tooltip {
          .label-text {
            color: #c9d1d9;
          }

          .help-icon {
            color: #6e7681;

            &:hover {
              color: #58a6ff;
            }
          }

          .api-link {
            background: rgba(24, 144, 255, 0.15);
            color: #58a6ff;

            &:hover {
              background: rgba(24, 144, 255, 0.25);
            }
          }
        }
      }

      /deep/ .ant-input,
      /deep/ .ant-input-password,
      /deep/ .ant-input-number,
      /deep/ .ant-select-selection {
        background: #141414;
        border-color: #2a2a2a;
        color: #c9d1d9;

        &:hover,
        &:focus {
          border-color: @primary-color;
        }
      }

      /deep/ .ant-input-number-input {
        background: transparent;
        color: #c9d1d9;
      }

      /deep/ .ant-select-arrow {
        color: #8b949e;
      }

      // Input trailing icons in dark mode (eye/clear/spinner) should stay readable
      /deep/ .ant-input-suffix .anticon,
      /deep/ .ant-input-clear-icon,
      /deep/ .ant-input-clear-icon .anticon,
      /deep/ .ant-input-number-handler-wrap {
        color: #8b949e;
      }

      /deep/ .ant-input-suffix .anticon:hover,
      /deep/ .ant-input-clear-icon:hover,
      /deep/ .ant-input-number-handler:hover .ant-input-number-handler-up-inner,
      /deep/ .ant-input-number-handler:hover .ant-input-number-handler-down-inner {
        color: #58a6ff;
      }

      .field-default {
        color: #6e7681;
      }
    }

    .settings-footer {
      background: #1c1c1c;
      border-top: 1px solid rgba(255, 255, 255, 0.06);
      box-shadow: 0 -4px 24px rgba(0, 0, 0, 0.25);
    }
  }
}

// 响应式适配
@media (max-width: 768px) {
  .settings-page {
    padding: 16px;

    .settings-layout {
      flex-direction: column;
      gap: 12px;
    }

    .settings-nav {
      flex: 0 0 auto;
      position: static;
      width: 100%;
      max-height: 280px;
    }

    .settings-detail {
      padding: 16px;
    }

    .ai-settings-panel {
      .ai-runtime-header {
        flex-direction: column;
      }

      .ai-runtime-actions {
        width: 100%;
        justify-content: space-between;
      }
    }

    .settings-footer {
      left: 0;
      padding: 12px 16px;
    }
  }
}
</style>
