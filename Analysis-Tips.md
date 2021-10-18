## Get Best Model Fit

Find best model fit is used to determine whether the trained model has captured median syllable durations that match the principal components' changepoints. If there are more than one trained models in `progress_paths['main_model_path']`, the feature returns the best model that matches the principal components' changepoints from a list of models.

The command supports comparison with respect to two objectives: `duration` and `jsd`. `duration` finds the model where **the median syllable duration** best matches that of the principal components' changepoints. `jsd` finds the model where **the distribution of syllable durations** best match that of the principal components' changepoints.

If there are multiple models in the inputted folder, then the outputted figure will plot multiple **dashed** distribution curves representing distributions of unselected models and 2 __solid__ distribution curves that show the "Best"/chosen model and the principal compoments' changepoint durations.

Below are examples of some comparative distributions that you can expect when using this tool:
<img height=400 width=400 src="https://drive.google.com/uc?export=view&id=1B6R4AGsQHaddwJj-48Pbd_5ZHOZvpttp">

<img height=400 width=400 src="https://drive.google.com/uc?export=view&id=1poLAAhNlAdM8T_1Ps6OMs6vNz03NGbgr">