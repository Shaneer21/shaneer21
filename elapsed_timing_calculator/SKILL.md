# Elapsed Timing Calculator

## Read the notation the user actually uses

- Copy the start and finish values exactly as the user wrote them before converting anything. Work out what each field means from that notation and from any known result the user gives, rather than forcing the values into a clock-time format.

- Treat a value such as 12:47:2500 as minute, second and a four digit fraction of a second when the surrounding work uses that form. Read the last field as ten-thousandths, so 2500 means 0.2500 seconds.

- Treat a value given as seconds with a fraction, such as a start of 47.2500 with a finish of 48.5000, as incomplete on its own. It does not say whether the finish falls in the same minute or a later one.

- Use a known elapsed result to settle the reading. Add whole minutes to the finish value until the difference matches the known result, and state how many minutes that took.

## Settle the minute wrap before answering

- Never assume the finish is in the same minute as the start when the leading field is missing, repeated or ambiguous. The two readings differ by exactly 60 seconds, so a silent assumption gives a confidently wrong answer.

- Show both readings when the wrap is not settled, naming each one plainly. Give the same-minute difference and the next-minute difference, and say which one matches any formula or result the user supplied.

- Read a working such as 60 minus start seconds plus finish seconds as the user stating the finish is in the next minute. Use that reading as the answer and fold it back into any calculator already delivered.

- Add 60 seconds for each whole minute between start and finish before subtracting. Apply the same idea across an hour boundary, where a finish minute of 00 can follow a start minute of 59.

- Show the working in the user's own terms, then the result. Keep the exact difference to the precision the inputs carry, and add the rounded form only when the user's sheet or result uses fewer decimal places.

## Build the calculator around the example

- Accept the exact notation the user sent, including digits-only entry that inserts the separators automatically when that is how they type the values at speed. Prefill the tool with their example so they can check it against their own sheet at a glance.

- Keep any mode the user already uses when adding a new notation. Add the new form beside the old one instead of replacing a working route.

- Show the subtraction as a working line as well as the big result, including the minute-wrap form when the finish is in a later minute. A result with no visible working cannot be checked against a paper log.

- Do the arithmetic in whole units of the smallest fraction the inputs carry, such as integer ten-thousandths, so floating point rounding never changes the last digit.

- Reject a seconds field of 60 or more with a plain message in the user's language, rather than silently carrying it into the next minute.

## Check before delivering

- Test the same-minute case, the next-minute case and the hour-wrap case with values whose differences you have worked out independently. Confirm each one before calling the calculator ready.

- Test any seconds-only mode with zero, one and two whole minutes added, and confirm it still reproduces the earlier example the user verified.

- State the reading you settled on when you deliver, in one short line. When the user corrects the reading, update the prefilled example and the working line to their version, not only the spoken answer.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask which minute the finish fell in only when neither a known result nor the user's working settles it, and offer the two candidate answers so the user can pick by recognition instead of explaining the notation.
