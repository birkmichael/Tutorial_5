- W05 · GitHub Copilot CLI · Used for: building the shop-helper agent from ready blocks; writing total_wait_days, its tests and docs/total-wait.md; committing · Checked by: copilot skill list, the lock by hand, /env, git status, uv run pytest, total_wait_days(1500) = 12 by hand

- Asked "What is the lead time for a 500km parcel?", answer: {
“Lead time” is ambiguous here:

• Transit: 4 days standard, 2 days express.
• Total wait: 6 days standard, 4 days express.

Which meaning do you intend?
}

After deleting mentions of the glossary and glossary skill in the agents file, copilot was restarted and asked the exact same string again. Answer: {
    A 500 km parcel takes 6 days total with standard service: 2 days packing + 4 days transit. Express service takes 4 days total.
}