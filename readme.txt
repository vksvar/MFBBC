%% Training Loss %%

% Transmission loss
loss_t = mse(t_pred, t_gt);

% Reconstruction loss
loss_J = mse(J_pred, J_gt);

% Total
loss = loss_t + 0.5 * loss_J;
