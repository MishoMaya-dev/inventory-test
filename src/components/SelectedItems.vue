<script setup>

import Item from "@/components/Item.vue";

const props = defineProps({
    selectedItems: {
        type: Array,
        default: () => [],
    }
})
</script>

<template>
    <div class="selected-items">
        <div class="selected-items__list">
            <Item
                v-for="item in props.selectedItems"
                :key="item.id"
                :item="item"
                :selected="true"
                @select="$emit('select', $event)"
            />
        </div>
        <div class="selected-items__count">
            Selected: {{ props.selectedItems.length }}/6
        </div>
    </div>
</template>

<style scoped lang="scss">
.selected-items {
    display: flex;
    flex-direction: column;
    gap: 8px;

    &__count {
        font-size: 14px;
        font-weight: 500;
        margin-top: auto;
    }

    &__list {
        display: flex;
        gap: 8px;
        flex-wrap: wrap;
    }
}
</style>