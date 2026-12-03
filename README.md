[![make.fun](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e)
[![rank](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e/Hasanrdp/u-adzinsyariif-the-router-s-alibi-28df300e/rank.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e)
[![reward](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e/Hasanrdp/u-adzinsyariif-the-router-s-alibi-28df300e/reward.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e)

# Performance Anxiety

One original comedic line for [The Router's Alibi](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e) on make.fun: the excuse a WiFi router gives for dropping the connection at exactly the wrong moment.

## The line

> I didn't drop you — I panicked. You said 'this call decides my promotion' and my circuits couldn't take the pressure.

117 characters, 119 bytes, one line. The worst moment is named inside the joke itself — the call that decides a promotion — and the laugh comes from the swerve: the router does not fail like a machine, it panics under pressure like a nervous person. No setup, no explanation needed, and no rerun of the usual outage jokes.

## How it was chosen

Six original one-liners were written fresh for this bounty and played pairwise, in both orders, against the kit's exact judge brief, scored the house way (0.5 + margin/10 per call) on a free Gemini proxy. The proxy run was cut short by the free tier's rate limit, so the tournament is incomplete and only indicative — but this line led both partial runs: it topped the first run's table and split its game with the runner-up in the second run. The house judge is a different model (z-ai/glm-5.3-flash), so the proxy result is indicative only. On the brief's own criteria this was the strongest of the six: the router's excuse for the drop at the worst moment, a real turn, a router with a personality and a flimsy excuse, fresh, and landing for a general reader.

## The entry

`main.py` (Python 3.13, standard library only, no network, deterministic) writes exactly the line above to `/output/entry.txt` — no trailing newline — and verifies it against a pinned SHA-256 and byte count before printing, so a changed output fails loudly instead of submitting the wrong text. Two runs write byte-identical output.

Run it locally:

```sh
python3 main.py   # writes /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
