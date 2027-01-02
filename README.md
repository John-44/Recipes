<div align="center">

<img src="images/Readme_banner.webp" alt="Oil painting of a man writing a recipe by candlelight, with golden streams of ideas flowing from open recipe books on the left into his new book on the right">

# The Recipe Repo

**The best of many recipes, merged into one.**<br>
Recipes for home cooks, written in Markdown and managed in Git.

[![Licence: CC BY-NC-SA 4.0](https://img.shields.io/badge/licence-CC%20BY--NC--SA%204.0-E4572E?style=flat-square&logo=creativecommons&logoColor=white)](LICENSE)
[![Written in Markdown](https://img.shields.io/badge/written%20in-Markdown-6A994E?style=flat-square&logo=markdown&logoColor=white)](Recipe_template.md)
[![Spelling: British English](https://img.shields.io/badge/spelling-British%20English-2A9D8F?style=flat-square)](Recipe_template.md#writing-style)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-7B5EA7?style=flat-square)](#contributing)

[Concept](#concept) · [Principles](#principles) · [Recipes](#recipes) · [How the recipes are written](#how-the-recipes-are-written) · [Contributing](#contributing) · [Licence](#licence)

</div>

## Concept

*The Recipe Repo* was born out of a personal need: I found that all the recipes I read for a particular dish seemed to miss out some ingredients, steps or important details. But the missed items in each recipe were different, so by reading 5 to 10 recipes for the same dish, I could arrive at an aggregate recipe that contained the best touches from all.

And wouldn't it be great to have a collection of recipes managed in Git and in Markdown format, that are succinct, pragmatic and straight to the point, and that anybody could provide feedback on or contribute to? That's what *The Recipe Repo* aims to do.

## Principles

The aggregated recipes are shaped and scoped according to the following principles:

| | Principle | What it means |
| :-: | --- | --- |
| 🎯 | **Aim high** | Each recipe should be the best, elevated version, while remaining practical to cook. |
| 🔬 | **Objective&nbsp;purpose** | Every step and instruction should contribute to the dish for a quantifiable reason. |
| ⚡ | **Embrace&nbsp;tech** | Old labour-intensive tools like mortar and pestle are out, high-speed blenders are in. |
| 🌡️ | **Pragmatic** | Utilise the easiest methods to achieve consistent results, e.g. use thermometers. |
| 🥫 | **Best&nbsp;ingredients** | Always use the best ingredients for the specific recipe.[^1] |
| 🧂 | **No&nbsp;superstitions** | For example, use MSG when it makes sense.[^2] |
| ✂️ | **Succinct** | Each recipe should contain only pertinent information, and be short and to the point. |
| ⚖️ | **Precise** | Every quantity, timing and temp should be exact, leaving nothing to guesswork. |

[^1]: Counterintuitively, this can sometimes mean using processed instead of fresh, e.g. canned pumpkin purée in [Pumpkin Pie](recipes/Pumpkin_pie.md).
[^2]: It's been proven that MSG is harmless, and can actually have a positive health impact by helping lower consumption of salt, see https://pmc.ncbi.nlm.nih.gov/articles/PMC5694874/ and https://www.theatlantic.com/health/archive/2023/05/msg-salt-intake-healthy/674025/

## Recipes

Every recipe is a Markdown file in [`recipes/`](recipes/).

| | Recipe | Course | Type |
| :-: | --- | --- | --- |
| 🍏 | [Apple and Blackberry Crumble](recipes/Apple_and_blackberry_crumble.md) | Desserts | Crumbles |
| 🥬 | [Blanched Wild Garlic](recipes/Blanched_wild_garlic.md) | Ingredient | Preserves |
| 🌶️ | [Chilli con Carne](recipes/Chilli_con_carne.md) | Mains | Stews |
| 🍖 | [Coca-Cola Ham](recipes/Coca_cola_ham.md) | Mains | Roasts |
| 🫗 | [Demi-Glace](recipes/Demi_glace.md) | Ingredient | Sauces |
| 🍆 | [Elevated Greek Moussaka](recipes/Elevated_greek_moussaka.md) | Mains | Bakes |
| 🫙 | [Granny Lea's Rhubarb Chutney](recipes/Granny_leas_rhubarb_chutney.md) | Condiments | Chutneys |
| 🫕 | [Greek Béchamel Sauce](recipes/Greek_bechamel_sauce.md) | Ingredient | Sauces |
| 🍆 | [Greek Home-Cooked Moussaka](recipes/Greek_home_cooked_moussaka.md) | Mains | Bakes |
| 🧆 | [Hummus](recipes/Hummus.md) | Starters, Snacks | Dips |
| 🍝 | [Midnight Spaghetti](recipes/Midnight_spaghetti.md) | Mains | Pasta dishes |
| 🥧 | [Pumpkin Pie](recipes/Pumpkin_pie.md) | Desserts | Pies |
| 🥩 | [Reverse Seared Ribeye with Pan Sauce](recipes/Reverse_seared_ribeye_with_pan_sauce.md) | Mains | Steaks |
| 🥔 | [Roast Potatoes](recipes/Roast_potatoes.md) | Sides | Roasts |
| 🥗 | [Russian Salad](recipes/Russian_salad.md) | Starters, Sides | Salads |
| 🥧 | [Shortcrust Pastry](recipes/Shortcrust_pastry.md) | Ingredient | Pastry |
| 🍝 | [Spaghetti alla Puttanesca](recipes/Spaghetti_alla_puttanesca.md) | Mains | Pasta dishes |
| 🫙 | [Tamarind Paste](recipes/Tamarind_paste.md) | Ingredient | Pastes |
| 🍗 | [Thai Green Chicken Curry](recipes/Thai_green_chicken_curry.md) | Mains | Curries |
| 🍃 | [Thai Green Curry Paste](recipes/Thai_green_curry_paste.md) | Ingredient | Pastes |
| 🌿 | [Thai Yellow Curry Paste](recipes/Thai_yellow_curry_paste.md) | Ingredient | Pastes |
| 🍤 | [Thai Yellow Prawn Curry](recipes/Thai_yellow_prawn_curry.md) | Mains | Curries |
| 🍲 | [Viennese Beef Goulash](recipes/Viennese_beef_goulash.md) | Mains | Stews |
| 🫕 | [Wild Garlic Dip](recipes/Wild_garlic_dip.md) | Starters, Snacks | Dips |

## How the recipes are written

- 📋 **[Recipe_template.md](Recipe_template.md)** defines the consistent Markdown format all the recipes are in.
- 📖 **[Terminology_glossary.md](Terminology_glossary.md)** enforces terminology consistency, so every recipe calls things by the same name.
- 🎨 **[Illustration_style_template.md](Illustration_style_template.md)** defines the style of the masthead images, so they look like one collection.
- 🚫 **[Declined_suggestions.md](Declined_suggestions.md)** lists suggestions that have already been considered and turned down.
- 🤖 **[AGENTS.md](AGENTS.md)** tells AI agents, such as Claude Code and Codex, how to work in this repository.

## Contributing

Bug reports and pull requests are gratefully accepted, and will be reviewed and actioned as appropriate. If you fork this repo, please do try to push any edits and additions back upstream, so others can benefit.

- 🐛 **Spotted a mistake?** [Open an issue](https://github.com/John-44/Recipes/issues), saying which recipe and step it's in.
- 🍳 **Adding or improving a recipe?** Follow the [template](Recipe_template.md) and the [glossary](Terminology_glossary.md), then open a pull request.
- 💡 **Got a suggestion?** Check [Declined_suggestions.md](Declined_suggestions.md) first, in case it's already been turned down.

> [!NOTE]
> As an opinionated editor, I can't guarantee that all change requests will be merged, but I'll try my best.

## Licence

<a href="https://creativecommons.org/licenses/by-nc-sa/4.0/"><img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/by-nc-sa.svg" alt="CC BY-NC-SA 4.0" width="88"></a>

*The Recipe Repo* is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/) (CC BY-NC-SA 4.0). In short, you can share and adapt the recipes, as long as you follow its terms:

- **Attribution:** give appropriate credit, link to the licence and say if you made changes.
- **NonCommercial:** don't use them for commercial purposes.
- **ShareAlike:** if you adapt them, share your version under the same licence.

The full legal code is in [LICENSE](LICENSE). By contributing, you agree that your contributions are licensed under the same terms.

---

© 2026 [John-44](https://github.com/John-44). Licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
