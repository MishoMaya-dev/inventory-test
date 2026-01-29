<script setup>
const emit = defineEmits(['select'])

const props = defineProps({
    item: {
        type: Object,
        required: true
    },
    selected: {
        type: Boolean,
        default: false
    }
})

const selectItem = () => {
    emit('select', props.item.id)
}
</script>

<template>
    <div
        class="item"
        :class="{'item--selected': selected}"
        @click="selectItem"
    >
        {{ item.name }}
    </div>
</template>

<style scoped lang="scss">
.item {
    width: 64px;
    height: 64px;
    border: 2px solid #000;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    user-select: none;

    &--selected {
        background-color: #dde4ff;
        border: 2px solid #a3b2ff;
    }
}
</style>