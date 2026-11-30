# Agent instructions

This repository is a playbook, not an app. When the user asks for Shopify speed work (PageSpeed, Lighthouse, Core Web
Vitals, LCP / TBT / INP / CLS, "make the store faster"):

1. Read `skills/shopify-speed-playbook/SKILL.md` in full and follow it in order: fill-in block, then sections 1-11.
2. Use `skills/shopify-speed-playbook/references/loader.liquid` (load-on-interaction loader) and
   `skills/shopify-speed-playbook/references/tools.md` (helper scripts to rebuild in the client's project folder).
3. The hard rules in section 2 override everything else: test copy only, no feature/visual/flow change, never publish or
   write the live theme without the owner's explicit OK for that push.
