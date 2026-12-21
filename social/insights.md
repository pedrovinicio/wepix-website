# WePix — Instagram insights

Maintained by the weekly run. Learnings drive posting times, hashtags, layouts and topic mix (see PLAYBOOK → Learning loop). Metric: score = likes + 3 × comments (reach/saves/shares aren't readable through Zapier).

## Current decisions
- 2026-10-05 — Starting defaults. Slots: Tue 12:00, Thu 12:00, Sat 10:00. Hashtag set A. Layout mix: rotate photo / phone / card. The account was idle from 2026-03-31 to now, so early numbers may be low while it warms up — don't change anything before ≥ 6 new posts.
- 2026-10-06 — Weekly run #1. Only 1 post with data (multimoeda, <3 days old: 5 likes, 1 comment, preliminary score 8) and followers flat at 817 → too little data, no time/topic changes. Still rotating within defaults: hashtag set **B** goes live on Tue chat-tempo-real and Sat feriadão (so B reaches 2 posts next week); layouts this week cover phone (Tue), card (Thu), photo (Sat). Experimental slot: Sat uses a seasonal hook (feriadão 12/10), following the baseline lesson that local/seasonal situations drove comments. Reach insights still blocked ((#10) permission error, retried 2026-10-06).
- 2026-10-12 — Weekly run #2. Data (read 2026-10-12): multimoeda 7/1 → 10, chat-tempo-real 6/0 → 6, quarto-maior 1/0 → 1, feriadão 1/0 → 1 (preliminary, 2 days old). Followers 817 → 814 (−3). Still < 6 automated posts, so slots stay at defaults. Signals so far: zero comments since the first post; the two Engajamento posts (card on Thu, photo on Sat) got 1 like each — but the holiday-weekend Sat post and a 4-day-old card are too few to blame the format yet. Changes this week (2 variables): (1) **no card layout** this week (weakest score) → phone (Tue) + photo + photo; (2) hashtag set **C** goes live on Thu and Sat (C revised before first use: #Churrasco/#Republica swapped for #Galera/#ContaDoBar so it fits non-churras topics). Tue uses set A (A gets its 3rd post). No Novidade: no new release since v1.3.0. Experimental slot: Sat festival/ingresso (new situation, tag-a-friend hook). Reach insights still blocked ((#10), retried 2026-10-12).
- 2026-10-19 — Weekly run #3. Data (read 2026-10-19): multimoeda 7/1 → 10, chat-tempo-real 6/0 → 6, quarto-maior 1/0 → 1, feriadão 1/0 → 1, conta-restaurante 3/0 → 3, ingresso-festival 2/0 → 2 (preliminary, 2 days old). Followers 814 → 813 (−1; −4 since automation started). 6 automated posts now: **zero comments on all 5 slot posts**. By type: Você sabia? avg 8 (n=2) vs Engajamento avg 1.75 (n=4). By layout: phone 6 (n=1), photo avg 3.5, card 1. By set (score/post): A 5.5, B 3.5, C 2.5 — but A/B are confounded with the Você sabia? posts. Times: no same-day comparison possible (every post in a slot ran at the default hour) → slots unchanged. Changes this week (2 variables): (1) **topic mix shifts toward Você sabia?** — Tue (convidar-galera, already prepared) + Thu (Pix Copia e Cola, phone) are both Você sabia?; Sat stays Engajamento as the experimental slot (noite de jogo/pizza, a new indoor situation, photo). (2) **Hashtag set C retired** (worst per post); both new posts use set **A** + topic tag. Next week: if Você sabia? keeps winning, test a second phone post vs a photo Você sabia? to separate type from layout. Reach insights still blocked ((#10), retried 2026-10-19).
- 2026-11-23 — Weekly run (first full insights update since 10-19; the weekly runs of 10-26 → 11-16 left the watchdog to prepare posts and never updated this file). Data read 2026-11-23, 18 automated posts. **Comments: 0 on every automated post since the 10-05 test.** Likes are 0–6 (baseline Jan–Mar: 7–37). Followers 813 → 797 (−16 in 5 weeks; −20 since automation started). By type (posts ≥ 3 days): Você sabia? avg 2.7 (n=6), Engajamento avg 1.7 (n=10), Dica carousel 3 (n=1). By layout: phone avg 2.8 (n=6 incl. carousel), photo 1.8 (n=10), card 1 (n=1). By hashtag set: B 3.0/post (n=4 counted), A 1.7 (n=11), C 2.5 (retired). Times: every post ran at its default hour → no same-day comparison, slots unchanged. Changes this week (2 variables): (1) **topic mix 2 × Você sabia? (phone) + 1 Engajamento** (Tue recibo, Thu chat/fotos, Sat churras); (2) **hashtag set B becomes the default** for all three posts (best score/post), A paused. Experimental: Sat uses a choice question ("carne, carvão ou cerveja?") and Thu asks for a number instead of "marca o amigo" — tag-a-friend has produced 0 comments in 10 posts. Reach insights still blocked ((#10), retried 2026-11-23 on 18104107307643835). Bigger picture: static images are not moving the account; baseline videos/carousels did 2–5× better → recommend Pedro approve Reels/carousels.

- 2026-11-30 — Weekly run. Data read 2026-11-30: **no new posts went out last week** (Tue 24/11, Thu 26/11, Sat 28/11 all missed — creating the per-post publish tasks from a scheduled run requires Pedro's approval, so none were created; the watchdog moved the three prepared posts to Tue 01/12, Thu 03/12, Sat 05/12). Final numbers for black-friday-viagem (9 days old): 0 likes, 0 comments → 0 — first emoji-vote CTA got nothing. Followers 797 → 794 (−3; −23 since automation started). No new data on set B / topic mix / CTA experiments, so **no variable changed this week**: the 01/12–05/12 posts keep last week's plan (2 × Você sabia? phone + 1 Engajamento photo, set B, number/choice CTAs). Their publish tasks could again NOT be created (same approval block) → Drive backups re-created with the new dates; Pedro must create/approve the tasks or post manually. No Novidade: app still at v1.3.0, no commits since last run. Reach insights still blocked ((#10), retried 2026-11-30 on 18104107307643835).
- 2026-12-07 — Weekly run. Data read 2026-12-07: **second week in a row with no posts** (last publish 2026-11-21; Tue 01/12, Thu 03/12, Sat 05/12 all missed for the same reason — publish-task creation from a scheduled run needs Pedro's approval; retried today for 2026-12-08, refused again). Late-arriving likes: editar-despesa 2 → 3, black-friday-viagem 0 → 1. Comments still 0 on every automated post. Followers 794 → 792 (−2; −25 since automation started on 2026-10-05). No Novidade (app still v1.3.0, no commits since 2026-11-28). With no new data, **no variable changed**: this week keeps the already-prepared posts (Tue 08/12 recibo, Thu 10/12 chat/fotos, Sat 12/12 churras; set B; number/choice CTAs). Drive backups re-created with the new dates. Reach insights still blocked ((#10), retried 2026-12-07 on 18104107307643835). Pipeline is effectively stalled until Pedro creates the three `WePix IG — …` tasks himself (or approves them in a live chat).
- 2026-12-14 — Weekly run. Data read 2026-12-14: **third week in a row with no posts** (last publish 2026-11-21; Tue 08/12, Thu 10/12, Sat 12/12 missed — the watchdog moved them to Tue 15/12, Thu 17/12, Sat 19/12). Creating the publish task for 15/12 was refused again (a scheduled run can't create scheduled tasks without Pedro's approval in a live turn), so the other two were not attempted. Likes/comments unchanged on every automated post (still 0 comments). Followers 792 → 789 (−3; −28 since automation started on 2026-10-05). No Novidade (app still v1.3.0, last commit 2026-10-02). No new data → **no variable changed**; the three prepared posts (set B, number/choice CTAs) stay as they are. Drive backups re-created with the new dates. Reach insights still blocked ((#10), retried 2026-12-14 on 18104107307643835). Pipeline stalled until Pedro approves the three `WePix IG — …` tasks in a live chat or creates them himself.
- 2026-12-21 — Weekly run. Data read 2026-12-21: one post went out since last run — **recibo-na-despesa (Tue 15/12, phone, Você sabia?, set B): 3 likes, 0 comments → 3** (6 days old), in line with the Você sabia?/phone average (~2.7–3). Its publish task had been created on 2026-12-14 (outside the weekly run) and fired fine. Comments still 0 on every automated post. Followers 789 → 788 (−1; −29 since automation started on 2026-10-05). No Novidade (app still v1.3.0, last commit 2026-10-02). With one new data point, **no variable changed**: Tue 22/12 chat/fotos and Thu 24/12 churras stay as prepared (set B, number/choice CTAs); the empty Sat 26/12 slot gets a new Engajamento photo post (ceia de Natal, choice-question CTA, set B + #Natal #CeiaDeNatal) — experimental slot is the post-holiday seasonal hook. Creating the 22/12 publish task was refused again (a scheduled run can't create scheduled tasks without Pedro's approval in a live turn), so 24/12 and 26/12 were not attempted. Reach insights still blocked ((#10), retried 2026-12-21 on 18214065700372727).
## Baseline (posts before automation, read 2026-10-05)
16 posts, 2026-01-09 → 2026-03-31, 817 followers. Best scores: launch post "Chegou o WePix!" (37 likes, 11 comments → 70), churrasco (21/7 → 42), launch video (23/4 → 35), Carnaval Recife/Olinda carousel (20/3 → 29). Weakest: humour-only posts without a situation people recognise ("amigo que sumiu", 7/0) and generic travel captions (8–14 likes, 0 comments).
Takeaways: concrete, relatable group situations (churrasco, Carnaval) with a question beat abstract slogans; local/seasonal hooks (Recife, Carnaval) worked. Topics already used — avoid repeating soon: churrasco, road trip, piquenique, Carnaval, "amigo que some", "detetive", "jeito brasileiro", generic "viagem com amigos".

## Followers
| Date | Followers |
| :-- | --: |
| 2026-10-05 | 817 |
| 2026-10-06 | 817 |
| 2026-10-12 | 814 |
| 2026-10-19 | 813 |
| 2026-11-23 | 797 |
| 2026-11-30 | 794 |
| 2026-12-07 | 792 |
| 2026-12-14 | 789 |
| 2026-12-21 | 788 |

## Hashtag sets
- **A** (paused 2026-11-23 — 1.7/post over 11 posts): #WePix #DividirContas #ViagemEmGrupo #ViagemComAmigos #FinançasPessoais #Pix + topic tag
- **B** (default from 2026-11-23 — best score/post): #WePix #DividirDespesas #RachaConta #Amigos #ControleFinanceiro #AppDeFinanças + topic tag
- **C** (retired 2026-10-19 — weakest score/post; live 2026-10-15 → 2026-10-17): #WePix #Pix #Rolê #Galera #ContaDoBar #VidaDeEstudante + topic tag

## Results
| Publish | Weekday | Hour | Layout | Type | Topic | Set | Likes | Comments | Score |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | --: | --: | --: |
| 2026-10-05 | Mon | 16:18 | photo | Você sabia? | Multimoeda (test post, off-slot) | A | 7 | 1 | 10 |
| 2026-10-06 | Tue | 12:00 | phone | Você sabia? | Chat em tempo real | B | 6 | 0 | 6 |
| 2026-10-08 | Thu | 12:00 | card | Engajamento | Dividir apê / quarto maior | A | 1 | 0 | 1 |
| 2026-10-10 | Sat | 10:00 | photo | Engajamento | Feriadão 12/10 casa de praia | B | 1 | 0 | 1 |
| 2026-10-15 | Thu | 12:00 | photo | Engajamento | Conta do restaurante: racha igual? | C | 3 | 0 | 3 |
| 2026-10-17 | Sat | 10:00 | photo | Engajamento | Ingresso do festival / amigo cobrador | C | 2 | 0 | 2 |
| 2026-10-20 | Tue | 12:00 | phone | Você sabia? | Convidar pelos recentes/contatos | A | 0 | 0 | 0 |
| 2026-10-22 | Thu | 12:00 | phone | Você sabia? | Pix Copia e Cola com valor certinho | A | 3 | 0 | 3 |
| 2026-10-24 | Sat | 10:00 | photo | Engajamento | Noite de jogo: quem pagou a pizza? | A | 2 | 0 | 2 |
| 2026-10-27 | Tue | 12:00 | photo | Você sabia? | Saldo verde/vermelho | A | 2 | 0 | 2 |
| 2026-10-29 | Thu | 12:00 | phone | Você sabia? | 100% grátis, sem anúncios | A | 3 | 0 | 3 |
| 2026-10-31 | Sat | 10:00 | photo | Engajamento | Compra do mercado | A | 1 | 0 | 1 |
| 2026-11-05 | Thu | 12:00 | photo | Engajamento | Quem paga a corrida? | A | 3 | 0 | 3 |
| 2026-11-07 | Sat | 10:00 | photo | Engajamento | Passeio de barco | A | 2 | 0 | 2 |
| 2026-11-10 | Tue | 12:00 | phone (carousel) | Dica | Como funciona em 4 passos | B | 3 | 0 | 3 |
| 2026-11-12 | Thu | 12:00 | photo | Engajamento | Réveillon: quem adianta a casa? | A | 1 | 0 | 1 |
| 2026-11-17 | Tue | 12:00 | photo | Engajamento | Confra de fim de ano | A | 1 | 0 | 1 |
| 2026-11-19 | Thu | 12:00 | phone | Você sabia? | Editar/excluir despesa (emoji-vote CTA) | B | 3 | 0 | 3 |
| 2026-11-21 | Sat | 10:00 | photo | Engajamento | Black Friday: passagem da viagem (emoji-vote CTA) | B | 1 | 0 | 1 |
| 2026-12-15 | Tue | 12:00 | phone | Você sabia? | Foto do recibo na despesa (moved from 11-24, 12-01, 12-08) | B | 3 | 0 | 3 |
| 2026-12-22 | Tue | 12:00 | phone | Você sabia? | Chat do grupo: rolê + fotos + despesas (moved from 11-26, 12-03, 12-10, 12-17; not yet published) | B | | | |
| 2026-12-24 | Thu | 12:00 | photo | Engajamento | Churras de verão (choice-question CTA; moved from 11-28, 12-05, 12-12, 12-19; not yet published) | B | | | |
| 2026-12-26 | Sat | 10:00 | photo | Engajamento | Ceia de Natal: quem pagou o quê? (choice-question CTA; not yet published) | B | | | |


