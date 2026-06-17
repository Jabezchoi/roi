# Dog Trainer Quiz Funnel — Ad Angles & Hooks

Hooks that feed into the quiz (`Dog Trainer Quiz Funnel.html`). All point to the same landing quiz; the **first 3 seconds / first line** is what changes. Match the ad angle to the service the client actually offers — don't run a board & train angle for a client who only does private lessons.

**Golden rules for quiz-funnel ads**
- The CTA is always *"Take the 60-second quiz"* / *"Find your dog's plan"* — never *"Buy now"* or *"Book now"* on cold traffic. The quiz is the low-friction yes.
- Lead with the **problem or the dream outcome**, not the program name. People search for *"my dog pulls,"* not *"board and train."*
- Localize: drop the city in primary text + creative ("Austin dog owners…").
- Use a real dog + real owner in creative. UGC/selfie-style video > polished studio ads for this niche.

---

## 1. Board & Train — "results without the daily work"
**Who it's for:** busy owners, frustrated DIYers, serious behavior problems.

**Video hooks (first line):**
- "What if you dropped your dog off untrained… and picked them up actually listening?"
- "I stopped trying to train my dog myself. Here's what I did instead."
- "Your dog isn't stubborn. You just don't have 3 hours a day to train them. We do."
- "POV: you get back a dog that walks on a loose leash, comes when called, and settles at home."

**Primary text openers:**
- "Tired of yelling 'NO' 100 times a day? Our board & train sends home a dog that actually listens — without you doing the heavy lifting. Take the 60-sec quiz to see if your dog's a fit 👇"
- "[City] dog owners: imagine 3 weeks from now, your dog is calm, obedient, and easy to live with. That's what board & train does. Find your dog's plan 👇"

**Image/static angles:** before/after (chaotic walk → loose leash) • "Drop off Friday, pick up a trained dog" • a calm dog in a "down-stay" with text "He used to be impossible."

---

## 2. Private / In-Home Training — "train together, one-on-one"
**Who it's for:** hands-on owners, bonding-focused, want to be involved.

**Video hooks:**
- "You don't need to send your dog away to fix this. You need the right plan."
- "Group classes didn't work? Here's why 1-on-1 changes everything."
- "Your dog behaves for the trainer but not for you — let's fix THAT."

**Primary text openers:**
- "Want to actually understand your dog — not just hand them off? Our in-home private training coaches YOU and your dog together. See your custom plan in 60 seconds 👇"
- "The problem isn't your dog. It's that no one's shown you how. Let's change that. Take the quiz 👇"

**Static angles:** owner + dog training together in living room • "Your dog. Your home. Your trainer." • checklist of skills ("loose leash, recall, place, manners").

---

## 3. Puppy Foundations — "start them off right"
**Who it's for:** new puppy owners (huge intent, very warm, impulse-friendly).

**Video hooks:**
- "Got a new puppy? The next 8 weeks decide the next 12 years."
- "The 3 things to teach your puppy BEFORE they hit 5 months."
- "Cute now. Chaos later — unless you do this early."

**Primary text openers:**
- "New puppy? 🐶 The habits they build right now last a lifetime. Get a custom puppy plan (potty, socialization, manners) in 60 seconds 👇"
- "Skip the hard months most new puppy owners suffer through. Take the puppy quiz 👇"

**Static angles:** puppy with chewed shoe vs. calm puppy • "Don't wait until 6 months" • a simple puppy milestone timeline.

> Puppy is your best *volume + low-CPL* angle — great for warming an audience even if they buy a bigger program later.

---

## 4. Service Dog Training — specialized, high intent, higher ticket
**Who it's for:** people with a disability/condition, or training their own dog into a service dog.

**Video hooks:**
- "Thinking about a service dog? Start here before you spend a dime."
- "You don't always have to buy a $20k service dog. Your dog may already qualify."
- "Can my dog become a service dog? Take this quick assessment."

**Primary text openers:**
- "Service dog training is specialized — and most people start wrong. Take our 60-sec assessment to see if your dog is a candidate and what tasks we can train 👇"
- "PTSD, mobility, medical alert — get an honest assessment of your dog's service-dog potential. Start the quiz 👇"

**Tone:** respectful, no hype, no medical claims. Lead with *honesty + assessment*, not promises. This audience is wary of scams — credibility wins.

---

## 5. Protection Work — premium, niche, careful targeting
**Who it's for:** security-minded owners, working-breed owners, sport prospects.

**Video hooks:**
- "A real protection dog is safe with your kids first — and a deterrent second."
- "Most 'protection dogs' are just aggressive dogs. Here's the difference."
- "Want a dog that protects your family without being a liability?"

**Primary text openers:**
- "A trained protection dog is calm, controlled, and safe at home — until you need them. See if your dog is a candidate in 60 seconds 👇"
- "Considering protection training? Get an honest assessment of your goals and your dog's suitability. Take the quiz 👇"

**Tone:** emphasize *control, stability, family-safe.* Avoid scary/violent imagery (Meta will reject it). Show a calm, obedient dog, not bite work, in the ad creative.

---

## Creative testing matrix (start here)
Run **3 angles × 2 formats** per service, judge on **cost-per-qualified-lead / cost-per-booked-call**, not CPL or CTR.

| Angle | UGC video | Static/before-after |
|---|---|---|
| Problem ("dog pulls/won't listen") | ✅ | ✅ |
| Dream outcome ("calm, obedient dog") | ✅ | ✅ |
| Curiosity / quiz ("Does your dog qualify?") | ✅ | ✅ |

**Audiences:** broad + local radius (Meta is best left broad now); layer interests only if volume is high. Retarget quiz starters who didn't finish, and finishers who didn't book.

**Optimize the campaign for the Lead event** fired on contact submit (see `submitLead()` in the HTML). Pass `recommendedProgram` so you can see which service each lead wants.

---

## Funnel KPIs to watch
- **Quiz start rate** (landing → Q1): aim 55–75%. Low = bad ad/landing match.
- **Quiz completion rate** (start → contact submit): aim 25–45%. Low = too many/too-heavy questions.
- **Lead → booked call**: aim 40–60% with fast follow-up (call within 5 minutes).
- **Cost per booked call** and **cost per close** = the only numbers that decide if the funnel wins.
