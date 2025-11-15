<script lang="ts">
  import { getComponentFromSchema, type ComponentConfig } from '$lib/utils/workflow';
  import { Input } from '@immich/ui';

  interface Props {
    schema: object | null;
    config: Record<string, unknown>;
  }

  let { schema = null, config = $bindable({}) }: Props = $props();

  const components = $derived(getComponentFromSchema(schema));

  function renderField(key: string, component: ComponentConfig) {
    switch (component.type) {
      case 'select': {
        return { component: 'select', props: component };
      }
      case 'multiselect': {
        return { component: 'multiselect', props: component };
      }
      case 'text': {
        return { component: 'text', props: component };
      }
      case 'textarea': {
        return { component: 'textarea', props: component };
      }
      case 'number': {
        return { component: 'number', props: component };
      }
      case 'switch': {
        return { component: 'switch', props: component };
      }
      default: {
        return { component: 'text', props: component };
      }
    }
  }
</script>

{#if components}
  <div class="flex flex-col gap-4">
    {#each Object.entries(components) as [key, component] (key)}
      {@const field = renderField(key, component)}
      <div class="flex flex-col gap-1">
        <code>DEBUG: {field.component}</code>
        <!-- Select component -->
        {#if field.component === 'select'}
          <label for={key} class="text-sm font-medium">
            {component.label}
            {#if component.required}<span class="text-red-500">*</span>{/if}
          </label>
          <select id={key} bind:value={config[key]} class="immich-form-input" required={component.required}>
            <option value="">Select...</option>
            {#each component.options || [] as option (option.label)}
              <option value={option.value}>{option.label}</option>
            {/each}
          </select>
          {#if component.description}
            <p class="text-xs text-gray-500 dark:text-gray-400">{component.description}</p>
          {/if}

          <!-- MultiSelect component -->
        {:else if field.component === 'multiselect'}
          <div class="text-sm font-medium">
            {component.label}
            {#if component.required}<span class="text-red-500">*</span>{/if}
          </div>
          <div class="flex flex-col gap-2">
            {#each component.options || [] as option (option.label)}
              <label class="flex items-center gap-2">
                <input
                  type="checkbox"
                  value={option.value}
                  checked={Array.isArray(config[key]) && (config[key] as unknown[]).includes(option.value)}
                  onchange={(e) => {
                    if (!Array.isArray(config[key])) {
                      config[key] = [];
                    }
                    const currentArray = config[key] as unknown[];
                    config[key] = e.currentTarget.checked
                      ? [...currentArray, option.value]
                      : currentArray.filter((v: unknown) => v !== option.value);
                  }}
                  class="immich-form-checkbox"
                />
                <span class="text-sm">{option.label}</span>
              </label>
            {/each}
          </div>
          {#if component.description}
            <p class="text-xs text-gray-500 dark:text-gray-400">{component.description}</p>
          {/if}

          <!-- Textare component -->
        {:else if field.component === 'textarea'}
          <label for={key} class="text-sm font-medium">
            {component.label}
            {#if component.required}<span class="text-red-500">*</span>{/if}
          </label>
          <textarea
            id={key}
            bind:value={config[key]}
            placeholder={component.placeholder}
            required={component.required}
            rows="4"
            class="immich-form-input"
          ></textarea>
          {#if component.description}
            <p class="text-xs text-gray-500 dark:text-gray-400">{component.description}</p>
          {/if}

          <!-- Number input -->
        {:else if field.component === 'number'}
          <label for={key} class="text-sm font-medium">
            {component.label}
            {#if component.required}<span class="text-red-500">*</span>{/if}
          </label>
          <Input
            id={key}
            type="number"
            bind:value={config[key] as string}
            min={component.min}
            max={component.max}
            required={component.required}
          />
          {#if component.description}
            <p class="text-xs text-gray-500 dark:text-gray-400">{component.description}</p>
          {/if}

          <!-- Switch component -->
        {:else if field.component === 'switch'}
          <label class="flex items-center justify-between gap-2">
            <div class="flex flex-col">
              <span class="text-sm font-medium">{component.label}</span>
              {#if component.description}
                <span class="text-xs text-gray-500 dark:text-gray-400">{component.description}</span>
              {/if}
            </div>

            <div>Render a switch here</div>
            <!-- <Switch bind:checked={config[key] as boolean} /> -->
          </label>

          <!-- Text input -->
        {:else}
          <label for={key} class="text-sm font-medium">
            {component.label}
            {#if component.required}<span class="text-red-500">*</span>{/if}
          </label>
          <Input
            id={key}
            bind:value={config[key] as string}
            placeholder={component.placeholder}
            required={component.required}
          />
          {#if component.description}
            <p class="text-xs text-gray-500 dark:text-gray-400">{component.description}</p>
          {/if}
        {/if}
      </div>
    {/each}
  </div>
{:else}
  <p class="text-sm text-gray-500">No configuration required</p>
{/if}
