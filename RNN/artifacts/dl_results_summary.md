# Deep Learning Results Summary

Generated from executed notebooks: `RNN/RNN_LSTM_GRU.ipynb`, `RNN/RNN_DAjobs_stocks.ipynb`, `RNN/Keras_tuner.ipynb`.

## Methods
- Multivariate recurrent forecasting of the Google Trends `Data Analysis` index using lagged stock features (`MSFT`, `AI`, `NVDA`, `GOOGL`).
- Chronological 70/15/15 split; `StandardScaler` fit on train only; 40-day sliding windows; 1-day horizon.
- High-impact fixes applied: `diff` target transformed back to level for metrics, naive persistence and Ridge baselines, walk-forward baseline check, early stopping, model checkpoints, residual diagnostics.
- Architectures: SimpleRNN, LSTM, GRU; Keras Tuner random search over architecture, units, dropout, recurrent dropout, L2, layers, and learning rate.

## Test Results (original index level; lower MAE/RMSE/MAPE is better)

                    Run                    Model      MAE     RMSE       R2    MAPE%
RNN_LSTM_GRU comparison      Naive (persistence) 0.160813 0.228522 0.977550 0.264447
RNN_LSTM_GRU comparison Ridge (flattened window) 1.285851 1.459754 0.083947 2.106029
RNN_LSTM_GRU comparison                SimpleRNN 0.288670 0.366394 0.942289 0.473344
RNN_LSTM_GRU comparison                     LSTM 0.168236 0.231519 0.976957 0.276708
RNN_LSTM_GRU comparison                      GRU 0.160700 0.229088 0.977439 0.264308
   DAjobs LSTM baseline      Naive (persistence) 0.160813 0.228522 0.977550 0.264447
   DAjobs LSTM baseline Ridge (flattened window) 1.285851 1.459754 0.083947 2.106029
   DAjobs LSTM baseline            LSTM baseline 0.185890 0.254964 0.972054 0.305577
   Keras Tuner champion    Tuned recurrent model 0.176668 0.246682 0.973840 0.290626

## Tuning
- Best trial: GRU, hidden_units=16, dropout=0.2, recurrent_dropout=0.0, l2=0.0001, layers=1, lr=0.007178.
- Search trials: 8; best validation MSE: 0.138615.

## Walk-forward Baseline Check (level MAE)

 fold  train_end_idx  n_test  naive_MAE  ridge_MAE  naive_RMSE  ridge_RMSE
    1            711     119   0.137563   0.351064    0.186604    0.449439
    2            922     119   0.132857   0.297331    0.199130    0.373069
    3           1133     119   0.149580   0.314360    0.224275    0.409901
    4           1344      41   0.209024   0.220648    0.258386    0.280234

## Key Takeaways
- Naive persistence remains the strongest comparator on the main test split and all walk-forward folds; tuned DL did not beat it on held-out data.
- In the fixed architecture comparison, GRU was best among recurrent models and essentially matched naive persistence; SimpleRNN was weakest.
- The previous negative R² results were an artifact of evaluating level forecasts in scaled model-space; corrected metrics are reported on reconstructed original levels.

## Artifacts
- `RNN/artifacts/rnn_lstm_gru/`: metrics, walk-forward baseline metrics, histories, predictions, best/final `.keras` checkpoints, comparison plot.
- `RNN/artifacts/rnn_dajobs_lstm_baseline/`: metrics, history, predictions, `.keras` checkpoints, training/test plots.
- `RNN/artifacts/keras_tuner/`: trials CSV, best hyperparameters, tuned metrics/predictions/model, tuning plot.