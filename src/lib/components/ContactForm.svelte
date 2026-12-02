<script lang="ts">
	import { Button } from '$lib/components/ui/button';
	import { Input } from '$lib/components/ui/input';
	import { Label } from '$lib/components/ui/label';
	import { Textarea } from '$lib/components/ui/textarea';
	import { toast } from 'svelte-sonner';
	import { MESSAGES } from '$lib/constants';

	const FORM_SUBMIT_URL = 'https://formsubmit.co/ajax/a570ca9c58c8c53d78e95c35b00d7fa6';

	// Form state
	let formData = $state({
		name: '',
		email: '',
		phone: '',
		household: '',
		preferences: '',
		message: ''
	});

	let isSubmitting = $state(false);
	let errors = $state<Record<string, string>>({});
	let submissionStatus = $state<'idle' | 'success' | 'error'>('idle');
	let submissionMessage = $state('');

	// We're moving — no longer accepting new inquiries
	const isClosed = true;

	// Validation
	function validateForm() {
		const newErrors: Record<string, string> = {};

		if (!formData.name.trim()) newErrors.name = 'Name is required';
		if (!formData.email.trim()) newErrors.email = 'Email is required';
		else if (!/\S+@\S+\.\S+/.test(formData.email)) newErrors.email = 'Please enter a valid email';
		if (!formData.household.trim()) newErrors.household = 'Household size is required';

		errors = newErrors;
		return Object.keys(newErrors).length === 0;
	}

	// Form submission
	async function handleSubmit(event: SubmitEvent) {
		event.preventDefault();

		if (isClosed) return;

		if (!validateForm()) {
			return;
		}

		isSubmitting = true;
		submissionStatus = 'idle';
		submissionMessage = '';

		const formElement = event.currentTarget as HTMLFormElement;
		const payload = new FormData(formElement);

		try {
			const response = await fetch(FORM_SUBMIT_URL, {
				method: 'POST',
				headers: {
					Accept: 'application/json'
				},
				body: payload
			});

			if (!response.ok) {
				const errorData = (await response.json().catch(() => ({}))) as { message?: string };
				throw new Error(errorData.message ?? 'Unable to send your message right now.');
			}

			submissionStatus = 'success';
			submissionMessage = MESSAGES.consultation.success;
			toast.success(submissionMessage);

			formElement.reset();
			formData = {
				name: '',
				email: '',
				phone: '',
				household: '',
				preferences: '',
				message: ''
			};
			errors = {};
		} catch (error) {
			submissionStatus = 'error';
			submissionMessage = error instanceof Error ? error.message : MESSAGES.consultation.error;
			toast.error(submissionMessage);
		} finally {
			isSubmitting = false;
		}
	}
</script>

{#if isClosed}
	<div class="closed-card" role="status">
		<div class="tape" aria-hidden="true"></div>

		<svg class="sawhorse" viewBox="0 0 160 90" aria-hidden="true">
			<defs>
				<pattern
					id="sawhorse-stripes"
					width="20"
					height="20"
					patternUnits="userSpaceOnUse"
					patternTransform="rotate(45)"
				>
					<rect width="10" height="20" fill="#e3b448" />
					<rect x="10" width="10" height="20" fill="#3d3b30" />
				</pattern>
			</defs>
			<g stroke="#708238" stroke-width="6" stroke-linecap="round">
				<line x1="36" y1="34" x2="22" y2="86" />
				<line x1="36" y1="34" x2="50" y2="86" />
				<line x1="124" y1="34" x2="110" y2="86" />
				<line x1="124" y1="34" x2="138" y2="86" />
			</g>
			<rect x="6" y="22" width="148" height="28" rx="6" fill="url(#sawhorse-stripes)" />
			<circle cx="36" cy="12" r="6" fill="#e3b448" />
			<circle cx="124" cy="12" r="6" fill="#e3b448" />
		</svg>

		<p class="eyebrow">Pardon our boxes</p>
		<h3 class="text-olive">We're closed for new business</h3>
		<p class="body">
			Olive &amp; Salt is packing up the pots and pans and moving, so we're no longer taking new
			inquiries.
		</p>
		<p class="signoff">Thank you for all the love. 🫒</p>
	</div>
{:else}
	<div class="bg-bone border-border rounded-2xl border p-4 py-8 shadow-lg sm:p-8">
		<div class="mb-8 text-center">
			<h3 class="text-olive mb-2 text-2xl font-bold">Let's Start the Conversation</h3>
			<p class="text-charcoal/80">
				Tell me about your food preferences and household. I will reach out within 24 hours to
				discuss your personalized service.
			</p>
		</div>

		<form
			class="space-y-6"
			action="https://formsubmit.co/imatson9@gmail.com"
			method="POST"
			onsubmit={handleSubmit}
		>
			<input type="hidden" name="_subject" value="New Olive & Salt inquiry" />
			<input type="hidden" name="_captcha" value="false" />
			<input type="hidden" name="_template" value="table" />
			<!-- Update with actual thank-you page when available -->
			<input type="hidden" name="_next" value="https://oliveandsalt.com/thanks" />
			<!-- Name and Email Row -->
			<div class="grid gap-4 sm:grid-cols-2">
				<div class="space-y-2">
					<Label for="name" class="text-charcoal">Your Name *</Label>
					<Input
						id="name"
						type="text"
						name="name"
						bind:value={formData.name}
						class="h-12 {errors.name ? 'border-red-400' : ''}"
						placeholder="Emma Smith"
					/>
					{#if errors.name}
						<p class="text-sm text-red-500">{errors.name}</p>
					{/if}
				</div>

				<div class="space-y-2">
					<Label for="email" class="text-charcoal">Email Address *</Label>
					<Input
						id="email"
						type="email"
						name="email"
						bind:value={formData.email}
						class="h-12 {errors.email ? 'border-red-400' : ''}"
						placeholder="emma@example.com"
					/>
					{#if errors.email}
						<p class="text-sm text-red-500">{errors.email}</p>
					{/if}
				</div>
			</div>

			<!-- Phone -->
			<div class="space-y-2">
				<Label for="phone" class="text-charcoal">
					Phone Number <span class="text-charcoal/60">(optional)</span>
				</Label>
				<Input
					id="phone"
					type="tel"
					name="phone"
					bind:value={formData.phone}
					class="h-12"
					placeholder="(555) 123-4567"
				/>
			</div>

			<!-- Household Size -->
			<div class="space-y-2">
				<Label for="household" class="text-charcoal">Tell me about your household *</Label>
				<Input
					id="household"
					type="text"
					name="household"
					bind:value={formData.household}
					class="h-12 {errors.household ? 'border-red-400' : ''}"
					placeholder="Family of 4, 2 adults and 2 kids (ages 8 & 12)"
				/>
				{#if errors.household}
					<p class="text-sm text-red-500">{errors.household}</p>
				{/if}
			</div>

			<!-- Dietary Preferences -->
			<div class="space-y-2">
				<Label for="preferences" class="text-charcoal">
					Dietary preferences or restrictions <span class="text-charcoal/60">(optional)</span>
				</Label>
				<Input
					id="preferences"
					type="text"
					name="preferences"
					bind:value={formData.preferences}
					class="h-12"
					placeholder="Vegetarian, gluten-free, nut allergies, etc."
				/>
			</div>

			<!-- Message -->
			<div class="space-y-2">
				<Label for="message" class="text-charcoal">
					Anything else you'd like me to know? <span class="text-charcoal/60">(optional)</span>
				</Label>
				<Textarea
					id="message"
					name="message"
					bind:value={formData.message}
					rows={4}
					class="resize-y"
					placeholder="Tell me about your schedule, favorite cuisines, cooking goals, or any questions you have..."
				/>
			</div>

			<!-- Submit Button -->
			<div class="pt-4">
				<Button type="submit" size="lg" class="h-12 w-full text-lg" disabled={isSubmitting}>
					{isSubmitting ? 'Sending...' : `Let's get cooking!`}
				</Button>
				<p class="text-charcoal/60 mt-3 text-center text-sm">
					{MESSAGES.consultation.responseTime}
				</p>
			</div>
		</form>
	</div>
{/if}

<style>
	.closed-card {
		position: relative;
		overflow: hidden;
		text-align: center;
		background: var(--bone);
		border: 1px solid var(--border);
		border-radius: 1rem;
		box-shadow: 0 10px 25px rgba(61, 59, 48, 0.08);
		padding: 3.5rem 1.5rem 2.75rem;
	}

	.tape {
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		height: 10px;
		background: repeating-linear-gradient(-45deg, #e3b448 0 14px, #3d3b30 14px 28px);
	}

	.sawhorse {
		display: block;
		width: 9rem;
		margin: 0 auto 1.75rem;
	}

	.eyebrow {
		color: var(--terracotta);
		opacity: 0.7;
		font-size: 0.8rem;
		font-weight: 600;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		margin-bottom: 0.5rem;
	}

	h3 {
		font-family: 'Merriweather', serif;
		font-size: 1.6rem;
		font-weight: 700;
		line-height: 1.3;
		margin-bottom: 0.75rem;
	}

	.body {
		max-width: 26rem;
		margin: 0 auto;
		color: rgba(51, 51, 51, 0.8);
		font-size: 1rem;
		line-height: 1.6;
	}

	.signoff {
		margin-top: 1.25rem;
		color: var(--terracotta);
		font-family: 'Merriweather', serif;
		font-style: italic;
	}
</style>
