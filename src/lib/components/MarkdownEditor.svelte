<script lang="ts">
	import { renderMarkdown } from '$lib/github/api';
	import { auth } from '$lib/github/auth.svelte';

	let {
		value = $bindable(''),
		placeholder = 'Write in Markdown…',
		rows = 6
	}: { value?: string; placeholder?: string; rows?: number } = $props();

	let tab = $state<'write' | 'preview'>('write');
	let previewHTML = $state('');
	let previewLoading = $state(false);
	let uploading = $state(false);
	let uploadError = $state<string | null>(null);
	let dragging = $state(false);

	// ⚠️ Replace with your actual Cloudflare Worker URL
	const WORKER_UPLOAD_URL = 'https://floral-star-d500.damien-farine.workers.dev/upload';
    const MAX_FILE_SIZE = 25 * 1024 * 1024; // 25 MB

	async function showPreview() {
		tab = 'preview';
		if (!value.trim()) {
			previewHTML = '<p class="text-fd-muted-foreground">Nothing to preview.</p>';
			return;
		}
		previewLoading = true;
		try {
			previewHTML = await renderMarkdown(value);
		} catch {
			previewHTML = '<p class="text-red-500">Preview failed.</p>';
		} finally {
			previewLoading = false;
		}
	}

	async function uploadFiles(files: FileList | null | undefined) {
		if (!files || files.length === 0) return;
		if (!auth.token) {
			uploadError = 'Please sign in before uploading files.';
			return;
		}

		uploading = true;
		uploadError = null;

		try {
			for (const file of Array.from(files)) {
				if (file.size > MAX_FILE_SIZE) {
					throw new Error(`"${file.name}" exceeds the 25 MB limit.`);
				}

				const formData = new FormData();
				formData.append('file', file);

				const res = await fetch(WORKER_UPLOAD_URL, {
					method: 'POST',
					headers: {
						Authorization: `Bearer ${auth.token}`
					},
					body: formData
				});

				const data = await res.json().catch(() => ({}));
				if (!res.ok) {
					throw new Error(data.error || `Upload failed (${res.status})`);
				}

				// Append the returned Markdown link into the editor
				value = value ? `${value.trimEnd()}\n\n${data.markdown}\n` : `${data.markdown}\n`;
			}
		} catch (err) {
			uploadError = err instanceof Error ? err.message : 'Upload failed.';
		} finally {
			uploading = false;
		}
	}

	function handleDrop(e: DragEvent) {
		e.preventDefault();
		dragging = false;
		uploadFiles(e.dataTransfer?.files);
	}

	function handlePaste(e: ClipboardEvent) {
		if (e.clipboardData?.files && e.clipboardData.files.length > 0) {
			e.preventDefault();
			uploadFiles(e.clipboardData.files);
		}
	}

	function handleFileInput(e: Event) {
		const input = e.currentTarget as HTMLInputElement;
		uploadFiles(input.files);
		input.value = '';
	}
</script>

<div class="overflow-hidden rounded-xl border border-fd-border bg-fd-card">
	<div class="flex items-center justify-between border-b border-fd-border bg-fd-muted/50 text-sm">
		<div class="flex">
			<button
				type="button"
				onclick={() => (tab = 'write')}
				class="px-4 py-2 transition-colors {tab === 'write'
					? 'border-b-2 border-fd-primary bg-fd-card font-medium'
					: 'text-fd-muted-foreground hover:text-fd-foreground'}"
			>
				Write
			</button>
			<button
				type="button"
				onclick={showPreview}
				class="px-4 py-2 transition-colors {tab === 'preview'
					? 'border-b-2 border-fd-primary bg-fd-card font-medium'
					: 'text-fd-muted-foreground hover:text-fd-foreground'}"
			>
				Preview
			</button>
		</div>

		{#if tab === 'write'}
			<label
				class="mr-3 cursor-pointer rounded-md px-2.5 py-1 text-xs font-medium text-fd-muted-foreground transition-colors hover:bg-fd-card hover:text-fd-foreground {uploading
					? 'pointer-events-none opacity-50'
					: ''}"
			>
				{uploading ? 'Uploading…' : '📎 Attach file'}
				<input
					type="file"
					multiple
					accept=".png,.jpg,.jpeg,.gif,.webp,.svg,.pdf,.zip,.7z,.txt,.md,.stl,.3mf,.obj,.amf,.step,.stp,.iges,.igs,.f3d,.fcstd,.scad,.blend,.brep,.gcode,.bgcode,.bin,.hex,.uf2"
					onchange={handleFileInput}
					disabled={uploading}
					class="hidden"
				/>
			</label>
		{/if}
	</div>

	{#if tab === 'write'}
		<div
			role="region"
			aria-label="Markdown editor dropzone"
			ondragover={(e) => {
				e.preventDefault();
				dragging = true;
			}}
			ondragleave={() => (dragging = false)}
			ondrop={handleDrop}
			class="relative transition-colors {dragging ? 'bg-fd-primary/10' : ''}"
		>
			<textarea
				bind:value
				{placeholder}
				{rows}
				onpaste={handlePaste}
				class="block w-full resize-y bg-transparent p-3 font-mono text-sm outline-none placeholder:text-fd-muted-foreground"
			></textarea>

			{#if dragging}
				<div
					class="pointer-events-none absolute inset-0 flex items-center justify-center border-2 border-dashed border-fd-primary bg-fd-card/80 text-sm font-medium text-fd-primary"
				>
					Drop images or .stl files to upload
				</div>
			{/if}
		</div>

		{#if uploadError}
			<div class="border-t border-fd-border bg-red-500/10 px-3 py-1.5 text-xs text-red-500">
				Upload error: {uploadError}
			</div>
		{/if}
	{:else}
		<div class="markdown min-h-24 p-3">
			{#if previewLoading}
				<p class="text-sm text-fd-muted-foreground">Rendering…</p>
			{:else}
				{@html previewHTML}
			{/if}
		</div>
	{/if}
</div>
