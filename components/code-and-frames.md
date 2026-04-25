---
title: Code & Frames
description: Code blocks, code groups, frames, columns, and accordions
---

# Code, Frames, Columns, Accordions

## Code blocks

Standard fenced code blocks with language hints get syntax-highlighted via
Shiki — light + dark themes, automatic.

```ts
import { z } from 'zod'

export const userSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  createdAt: z.string().datetime(),
})

export type User = z.infer<typeof userSchema>
```

```bash
# install
pnpm add zod
```

```json
{
  "name": "acme",
  "version": "2.4.0"
}
```

## Inline math

The mass-energy equivalence: $E = mc^2$.

Block math:

$$
\int_0^\infty \frac{\sin x}{x}\,dx = \frac{\pi}{2}
$$

## Frames

Use `frame` to wrap visual content (images, videos, embeds) with an optional
caption.

::frame{caption="Production deploy flow"}
![Deploy diagram placeholder](https://placehold.co/720x320/e2e8f0/475569?text=Deploy+flow)
::

## Columns

::columns{cols="2"}

### Column one

Markdown works as expected, including lists:

- One
- Two
- Three

### Column two

Code blocks too:

```python
print("hello")
```

::

## Accordions

Useful for FAQs and progressive disclosure.

::accordion

::accordionItem{title="What regions do you run in?"}
We currently operate 38 PoPs across North America, Europe, Asia-Pacific, and
South America. Latency-aware routing is automatic.
::

::accordionItem{title="How do you handle DDoS?"}
All traffic flows through our scrubbing layer, which mitigates volumetric and
application-layer attacks before requests reach your service.
::

::accordionItem{title="Can I bring my own TLS certificate?"}
Yes — Enterprise plan only. Otherwise, we issue and rotate Let's Encrypt
certificates for you.
::

::

## Tables

| Plan       | PoPs | Concurrency | Custom domains |
| ---------- | ---: | ----------: | -------------: |
| Free       |    8 |          50 |              1 |
| Pro        |   38 |       1,000 |             10 |
| Team       |   38 |      10,000 |            100 |
| Enterprise |   38 |    unlimited |      unlimited |
