<script setup>

import Item from "@/components/Item.vue";

const props = defineProps({
    selectedItem: {
        type: Object,
        default: () => ({}),
    }
})
</script>

<template>
    <div class="selected-item">
        <Item
            v-if="selectedItem && selectedItem.id"
            :item="selectedItem"
            :selected="true"
            @select="$emit('select', $event)"
        />
    </div>
</template>

<style scoped lang="scss">
.selected-item {
    display: flex;
    align-items: center;
    justify-content: center;
    height: 100%;
}
</style>