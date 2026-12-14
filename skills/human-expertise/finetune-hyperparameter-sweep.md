# Choosing a learning rate for fine-tuning

A published learning rate is a starting point. Its effect depends on the objective, trainable parameters, optimizer, batch size and training length. Include the reference value in a log-spaced sweep and hold the other settings fixed.

## Compare behavior across rates

Decide how to measure the target behavior and preserved capabilities before training. Compare each run with the base model on the same validation examples. Use loss, gradient norms and rewards to diagnose instability. A smooth loss curve can accompany a model that learned a formatting shortcut.

If the strongest acceptable run sits on the edge of the grid, extend that side within the available budget. Confirm the selected configuration on held-out examples. For generated multiple-choice answers, check [answer extraction](answer-measurement.md) across rates.

## When the sweep fails

Inspect a few predictions and labels before investing in another run. If every stable rate misses the target, examine adapter rank and scaling, trainable modules, effective batch size, steps, objective and data quality. Change one factor at a time so the comparison remains interpretable.

Report the range tested and which criteria failed. A failed training setup leaves the mechanism of the intended learned behavior unresolved. See [training diagnostics](training-and-execution.md).
