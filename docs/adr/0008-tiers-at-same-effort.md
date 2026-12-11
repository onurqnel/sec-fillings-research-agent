# The tier benchmark runs every tier at the same effort

Haiku, Sonnet and Opus 5.5 all run at effort `medium` with adaptive thinking in the benchmark, and every Record notes the effort, so accuracy differences come from the tier rather than from each tier's default effort (Sonnet 5.5 defaults to `high`). Running each tier at its own default would mix the two effects; an effort sweep per tier would cost about three times as much. The price is that a tier might do better at another effort than the benchmark shows.
