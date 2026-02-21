# cat-frame-prominence

Evaluates how prominently a cat features as the subject of a photograph by scoring three qualities: its size relative to the overall image, its positioning within the frame's geometry, and its visual weight against the surrounding environment. High scores mean the cat commands the frame; low scores mean it is a minor detail.

## Input

The function accepts a single required field:

| Field | Type | Required | Description |
|---|---|---|---|
| `photograph` | `image` | Yes | A photograph containing at least one cat. |

The photograph can be of any style, quality, or origin — a professional studio portrait, a casual phone snapshot, or anything in between. The only requirement is that at least one cat is present somewhere in the image. The function does not evaluate the technical quality of the photograph, the beauty or breed of the cat, or the artistic merit of the composition. It evaluates only the cat's prominence as the subject.

## Output

The function returns a scalar score between **0** and **1**.

- **Scores near 1.0** indicate the cat commands the photograph. It is large, well-positioned, and visually dominant — unmistakably the reason the photograph was taken.
- **Scores near 0.5** indicate moderate prominence. The cat is present and visible but does not fully dominate the frame — it may be moderate in size, positioned without strong compositional intent, or competing with a busy environment.
- **Scores near 0.0** indicate the cat is a minor detail. It is small, poorly positioned, or lost among the visual noise of its surroundings — an incidental element in someone else's photograph.

## What It Evaluates

The function assesses three distinct qualities. Each captures a different dimension of what it means for a cat to be prominent within a photograph, and the final score reflects their combined effect.

### 1. Size

How much visual real estate does the cat occupy relative to the overall frame?

A cat that fills a generous portion of the image — through tight framing, close proximity, or deliberate cropping — demonstrates strong size. A cat that appears small, distant, or dwarfed by empty space demonstrates weak size. This is the most immediate and intuitive dimension of prominence: a cat that is too small in the frame faces an uphill battle to feel like the subject, regardless of how well it scores on the other qualities.

**Strong size:** The cat fills most of the frame. The photographer got close and made the cat large.
**Weak size:** The cat is a small shape within a much larger scene, occupying only a sliver of the image.

### 2. Positioning

Is the cat placed in a location within the frame that carries compositional authority?

Certain positions within a photograph hold more visual power than others. A cat placed at or near the center, or along natural focal points where the viewer's eye tends to land, occupies a position of strength — it signals that the photographer composed the shot around the cat. A cat pushed to the far edge, tucked into a corner, or left in a peripheral region suggests it was not the compositional priority.

**Strong positioning:** The cat sits at the center or along a strong focal point. The composition feels deliberate and built around the cat.
**Weak positioning:** The cat is at the margin of the frame, in a region the eye visits last, suggesting it was incidental to the composition.

### 3. Visual Weight

Does the cat command attention relative to its surrounding environment?

This is the most nuanced quality, because it depends not only on the cat but on everything else in the photograph. A cat against a clean, minimal background carries enormous visual weight even at modest size — the simplicity of the environment funnels all attention toward the cat. A cat in a busy, cluttered scene filled with competing objects, patterns, people, or other animals must fight harder to assert itself. Visual weight measures whether the cat wins this competition or is swallowed by the noise.

**Strong visual weight:** The environment serves the cat. Whether through simplicity, contrast, or sheer presence, the cat rises above its surroundings as the undeniable focal point.
**Weak visual weight:** The environment overpowers the cat. The scene is too busy or visually dominant, and the cat blends in or gets lost.

## Use-Cases

- **Content platforms** — Surface photographs where the cat is truly the star, filtering out images where it is too small or peripheral to satisfy viewers searching for cat content.
- **E-commerce** — Enforce listing photo standards for cat-related products, ensuring product images showcase the animal with sufficient presence and clarity.
- **Social media** — Prioritize engaging cat content by understanding that a photograph where the cat fills the frame resonates differently than one where the cat is a speck in the background.
- **Adoption and veterinary platforms** — Ensure profile photos of cats awaiting homes present the animal with enough visual presence to form a connection with potential adopters.
- **Photo curation and organization** — Automatically categorize or rank cat photographs by subject prominence for albums, galleries, or search results.

## Philosophy

The core question this function answers is: *does this photograph feel like it was taken of the cat, or does it merely happen to contain one?* A photograph where the cat is prominent is categorically different from one where the cat is an afterthought. Prominence emerges when all three qualities converge — when the cat is given enough space, placed with enough intention, and carries enough visual authority to feel like the undeniable reason the photograph exists.