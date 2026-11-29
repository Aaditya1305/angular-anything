<script lang="ts">
  import type { Task } from './types';

  let { task, ontoggle, ondelete }: { task: Task; ontoggle: (id: number, done: boolean) => void; ondelete: (id: number) => void } = $props();
  const id = $derived(`task-${task.id}`);
</script>

<li class={task.done ? 'task is-done' : 'task'}><input type="checkbox" {id} checked={task.done} onchange={() => ontoggle(task.id, !task.done)} /><label for={id}>{task.title}</label><button type="button" class="btn btn-icon" aria-label={`Delete ${task.title}`} onclick={() => ondelete(task.id)}>×</button></li>

<style>
  .task {
    display: flex;
  }
</style>
