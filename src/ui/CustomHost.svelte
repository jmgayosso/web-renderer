<script lang="ts">
    import {createEventDispatcher, onDestroy} from 'svelte'
    import {get} from 'svelte/store'

    import {customDialog, props} from './state'
    import type {CustomDialog as CustomDialogType, UserInterfaceProps} from './state'

    const dispatch = createEventDispatcher<{cancel: any; complete: any}>()

    let container: HTMLDivElement
    let cleanup: (() => void) | undefined
    let previousProps: UserInterfaceProps | undefined
    let currentDialog: CustomDialogType | undefined
    let listenersAttached = false

    function applyDialog() {
        if (!container) return

        if (cleanup) {
            cleanup()
            cleanup = undefined
        }

        if (!currentDialog) {
            if (previousProps) {
                props.set(previousProps)
                previousProps = undefined
            }
            container.innerHTML = ''
            return
        }

        if ((currentDialog.title !== undefined || currentDialog.subtitle !== undefined) && !previousProps) {
            previousProps = get(props)
        }

        if (currentDialog.title !== undefined || currentDialog.subtitle !== undefined) {
            props.update((current) => ({
                ...current,
                ...(currentDialog.title !== undefined ? {title: currentDialog.title} : {}),
                ...(currentDialog.subtitle !== undefined ? {subtitle: currentDialog.subtitle} : {}),
            }))
        }

        const result = currentDialog.render(container)
        if (typeof result === 'function') {
            cleanup = result
        }
    }

    function forwardCancel(event: Event) {
        const detail = (event as CustomEvent).detail
        dispatch('cancel', detail)
        event.stopPropagation()
    }

    function forwardComplete(event: Event) {
        const detail = (event as CustomEvent).detail
        dispatch('complete', detail)
        event.stopPropagation()
    }

    function attachDomListeners() {
        if (!container || listenersAttached) return
        container.addEventListener('cancel', forwardCancel as EventListener)
        container.addEventListener('complete', forwardComplete as EventListener)
        listenersAttached = true
    }

    function detachDomListeners() {
        if (!container || !listenersAttached) return
        container.removeEventListener('cancel', forwardCancel as EventListener)
        container.removeEventListener('complete', forwardComplete as EventListener)
        listenersAttached = false
    }

    const unsubscribe = customDialog.subscribe((value) => {
        currentDialog = value
        applyDialog()
    })

    $: if (container) {
        attachDomListeners()
        applyDialog()
    }

    onDestroy(() => {
        unsubscribe()
        detachDomListeners()
        if (cleanup) {
            cleanup()
        }
    })
</script>

<div bind:this={container} style="min-height: 320px;"></div>
