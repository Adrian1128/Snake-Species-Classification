# TODO

do:
- label smoothing

try:
- higher resolution
- bigger batch size
- less trainable layers

# AI suggestions:
## Claude:
- evaluate_model: class_to_venomous could throw keyerror, use df instead of val_df
- create_cnn: more pooling or deeper network
- stratifiedgroupkfold
- cnn.fit: use 15-20 epochs
- transfer_learning: could try smaller models (v2s, b3), these could be less prone to overfitting
- warmup: 2-3 epochs is fine
- finetune: uncomment the for cycle, stronger augmentation, label smoothing, weight decay, smaller model
## ChatGPT:
- merge-hez: validate: many-to-one
- evaluate_model: 4th return value should be called mean_error_cost