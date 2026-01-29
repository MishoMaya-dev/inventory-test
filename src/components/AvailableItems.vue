<script setup>

import Item from "@/components/Item.vue";

const props = defineProps({
    items: {
        type: Array,
        default: () => [],
    },
    selectedIds: {
        type: Array,
        default: () => []
    }
})
</script>

<template>
    <div class="items-grid">
        <Item
            v-for="item in props.items"
            :key="item.id"
            :item="item"
            :selected="selectedIds.includes(item.id)"
            @select="$emit('select', $event)"
        />
    </div>
</template>

<style scoped lang="scss">
.items-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, 64px);
    gap: 12px;
    align-content: flex-start;
    cursor: pointer;
}
</style>