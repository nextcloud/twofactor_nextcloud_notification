<!--
  - SPDX-FileCopyrightText: 2018 Nextcloud GmbH and Nextcloud contributors
  - SPDX-License-Identifier: AGPL-3.0-or-later
-->

<script setup>
import { showError } from '@nextcloud/dialogs/toast'
import { t } from '@nextcloud/l10n'
import { ref } from 'vue'
import { useStore } from 'vuex'
import NcFormBox from '@nextcloud/vue/components/NcFormBox'
import NcFormBoxSwitch from '@nextcloud/vue/components/NcFormBoxSwitch'

const store = useStore()
const enabled = ref(store.state.enabled)
const saving = ref(false)

/**
 * Persist the switch state
 *
 * @param {boolean} value New switch state
 */
async function toggleEnabled(value) {
	// Not disabled while saving, so the switch keeps focus
	if (saving.value) {
		return
	}
	enabled.value = value
	saving.value = true
	try {
		enabled.value = await store.dispatch(value ? 'enable' : 'disable')
	} catch (error) {
		console.error(error)
		enabled.value = store.state.enabled
		showError(t('twofactor_nextcloud_notification', 'Could not update two-factor authentication setting'))
	} finally {
		saving.value = false
	}
}
</script>

<template>
	<NcFormBox>
		<NcFormBoxSwitch
			:modelValue="enabled"
			:label="t('twofactor_nextcloud_notification', 'Nextcloud notifications')"
			:description="t('twofactor_nextcloud_notification', 'Authenticate using a device that is already logged in to your account')"
			@update:modelValue="toggleEnabled" />
	</NcFormBox>
</template>
