# Save to Printify

You write the text. That uses no MakeBox AI allowance. `optimize_printify_draft` does use it: call it only if the seller asks for MakeBox's own AI and agrees to the cost it shows first.

1. Show the new title, all 13 tags and the description next to the text now. Ask for a yes or changes.
2. `update_printify_draft` with `draft_id` and the `revision` from the last read. This saves the text in MakeBox only. The title has up to 140 characters. There must be exactly 13 different tags of up to 20 characters.
3. `apply_printify_draft` without `confirm`. It shows the exact before and after and gives a `preview_key`. Show it and ask for a clear yes to write it to Printify.
4. After that yes: the same call with `confirm: true`, the `preview_key` and the `title` as in the preview. One product for each call.
5. Only an answer that says it is verified means the text is in Printify. If it is unconfirmed, call `refresh_printify_draft` once and report what Printify holds. Do not write again by yourself.

The product changed in Printify since the import: read it again with `refresh_printify_draft`, show the difference and start from step 1.

Tell the seller at the end: MakeBox published nothing to Etsy. They publish the product from Printify. If it is already on Etsy, they publish it again there and choose which details to send.
