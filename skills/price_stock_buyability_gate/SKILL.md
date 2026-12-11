# Price and Stock Buyability Gate

## Apply this correction

- Apply this correction alongside Price and Stock Checks whenever you report a price, stock result, restock, deal alert or purchase recommendation.

- Treat a stated price or an in stock label as a lead until the checks below pass in the same verification pass.

## Verify buyability and stock scope

- Confirm a live purchase path on the store page or in a live browser task, such as add to cart, buy online, reserve for pickup or a named in store purchase route.

- Report an email availability alert, a notify me button or a page with no purchase action as not buyable online.

- State the stock scope exactly as verified, separating online stock, delivery stock and stock at each named physical store.

- Avoid generalizing stock at one store to other stores, a city area or online availability.

- Re-read the store product page during the current check before alerting the user to act, and start a live browser task when the available copy is stale, undated or from an earlier run.

- Record the date and time of the verification in the report or alert so the user can judge how fresh the price and stock claim is.

## Confirm the exact variant and true total

- Confirm the exact model, variant, condition and pack contents against every requirement that decides whether the product is correct.

- Confirm market specific requirements from the store page or the manufacturer specification for that market variant, such as operating system included, keyboard layout, size, capacity or compatibility.

- Confirm what is included in the box when a missing item affects use or cost, such as a charger, power adapter, cable or required accessory, including the required specification when it matters.

- Calculate the true total from the verified price plus any required item that is not included and any shipping or fees the store shows.

- Compare the true total with the user budget and show both the headline price and the true total whenever they differ.

- Label any requirement, inclusion or cost you could not confirm as unconfirmed, and avoid claiming the offer fits the budget until the true total is known.

## Present verified and unconfirmed results separately

- Use verified, buyable or actionable language only when buyability, stock scope, current price, exact variant and true total were all confirmed in the same check.

- Present anything missing a gate item as a lead or unconfirmed result, name the missing check, and give the concrete next step that would settle it.

- Write the same gate into a scheduled watch job body, so each run re-verifies price, purchase path, stock scope, variant and true total before sending an actionable alert.

- Send a prompt correction when a later check changes an earlier price, stock or buyability claim, stating the earlier claim and the corrected fact.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Check another seller of the same exact variant when one store cannot confirm buyability, stock scope or a required inclusion.

- Offer a price or restock watch when the product is right but no verified buyable offer fits the budget yet.

- Give the user a short store call checklist when the only verified route is physical stock, covering reservation, exact variant, included items and total price.
