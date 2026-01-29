<script setup>

import SelectedItems from "@/components/SelectedItems.vue";
import SelectedItem from "@/components/SelectedItem.vue";
import AvailableItems from "@/components/AvailableItems.vue";

import { AVAILABLE_ITEMS, INVENTORY_ITEMS } from "@/mocks.js";

import { ref } from "vue";

const MAX_USER_ITEMS = 6

const userInventory = ref(INVENTORY_ITEMS)
const availableItems = ref(AVAILABLE_ITEMS)
const userSelectedItems = ref([])
const availableSelectedItem = ref(null)


const selectUserItem = (id) => {
    const exists = userSelectedItems.value.find(i => i.id === id)

    if (exists) {
        userSelectedItems.value = userSelectedItems.value.filter(i => i.id !== id)
        return
    }

    if (userSelectedItems.value.length >= MAX_USER_ITEMS) return

    const item = userInventory.value.find(i => i.id === id)
    if (item) {
        userSelectedItems.value.push(item)
    }
}
const selectAvailableItem = (id) => {
    if (availableSelectedItem.value?.id === id) {
        availableSelectedItem.value = null
    } else {
        availableSelectedItem.value =
            availableItems.value.find(i => i.id === id) || null
    }
}

</script>

<template>
    <div class="items">
        <div class="items__user">
            <SelectedItems
                :selectedItems="userSelectedItems"
                @select="selectUserItem($event)"
            />
            <AvailableItems
                :items="userInventory"
                :selectedIds="userSelectedItems.map(i => i.id)"
                @select="selectUserItem($event)"
            />
        </div>
        <div class="items__available">
            <SelectedItem
                :selectedItem="availableSelectedItem"
                @select="selectAvailableItem($event)"
            />
            <AvailableItems
                :items="availableItems"
                :selectedIds="availableSelectedItem ? [availableSelectedItem.id] : []"
                @select="selectAvailableItem($event)"
            />
        </div>
    </div>
</template>

<style scoped lang="scss">
.items {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
    padding: 24px;
    height: 100vh;
    box-sizing: border-box;

    &__user,
    &__available {
        display: grid;
        grid-template-rows: auto 1fr;
        gap: 16px;
    }

    &__user > :first-child,
    &__available > :first-child {
        min-height: 120px;
        border: 2px solid #000;
        padding: 12px;
        box-sizing: border-box;
    }

    &__user > :last-child,
    &__available > :last-child {
        border: 2px solid #000;
        padding: 12px;
        box-sizing: border-box;
        overflow: auto;
    }
}
</style>