# Claude Fable 5.2 Desktop (`fable-5-2-r3`) — Adaptive Reasoning Harness

**claude-fable-5-2-free** (`fable-5-2-r3`) delivers a **TypeScript** context-budget and streaming router for Anthropic's `claude-fable-5-2` / `Mythos 5.2` desktop workflow — supporting 1M-token workspaces, 128K output ceilings, and adaptive thinking effort tiers.

<img width="1300" height="867" alt="images1" src="https://github.com/user-attachments/assets/e2a81381-6ada-4517-af0b-80739f1bb596" />
<img width="1535" height="1024" alt="images2" src="https://github.com/user-attachments/assets/abe674b0-b8e3-4583-a0a8-d9721ac17751" />
<img width="299" height="168" alt="images3" src="https://github.com/user-attachments/assets/e72abead-cf16-4bdc-9c15-975745ad6c59" />
<img width="1536" height="2048" alt="images4" src="https://github.com/user-attachments/assets/5bdf598d-656d-4873-91ce-de88193668aa" />

## Adaptive Thinking & 1M Context Budget

- **Dynamic Effort Scaling**: Balances `fast`, `standard`, and `deep` reasoning passes based on repository diff size and interactive latency targets.
- **Prompt Caching & Streaming**: Tracks cache-hit token savings across multi-turn coding sessions with explicit 128K output caps.
- **IDE & CLI Interop**: Emits typed JSON workspace manifests compatible with desktop coding clients and local agent runners.
<img width="629" height="487" alt="images5" src="https://github.com/user-attachments/assets/de6260cc-3643-4dc0-8937-d353267530ae" />
<img width="608" height="504" alt="images6" src="https://github.com/user-attachments/assets/7a5049b2-12f4-4ad5-91e7-120dad8f7ba5" />

## TypeScript Budget Calculator CLI

```bash
npm install
npx tsc --noEmit
npx tsx src/fableCli.ts --effort deep --input-k 320 --cache-hit 0.85
```
<img width="554" height="554" alt="images7" src="https://github.com/user-attachments/assets/c1c42954-be16-415e-ae5a-6b02762374c6" />
