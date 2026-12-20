# Novel Recipe Generation - Constraint (Cuisine constraint) Optimization

Model is stred in output_model folder. All files inside are necessary for recipe generation.



All the .ipynb files were made and run in the following sequence:

1. Food.com Scraper.ipynb: 
    Contains code for scraping all x=400000 recipes from Food.com. Then it finds keywords in them to label their cuisines. If no cuisine label was founds, recipe is discarded from the dataset as it won't be usable. After discarding recipes left in dataset: apprx. 50000.

2. Dataset_Pre_processing_and_Uniqueness_Metric_Calculation.ipynb: 
    Contains code for pre-processing the data and generating train, test set. It also computes uniqueness values for different ingredients respective to specific cuisines. It takes as input recipes_data.csv and the relevant files which it outputs are as follows: recipes_data_train.json, recipes_data_test.json, train_recipe_dataset.txt, test_recipe_dataset.txt, output_uniqueness_index.csv.

3. Model_Building_and_Tokenisation.ipynb:
    Contains code to add special tokens to tokenizer for our recipe generation task. It also involves code to form tokenised h5 files for train and val dataset which are only used for training the model. The recipe structure to train the model on is also modified to appear in a single string before tokenisation and finally feeding into model. This file is to be run on kaggle to train model. Multiple checkpoints will regularly be saved. since kaggle stops notebooks after 12 hrs we have saved last checkpoints. Then we used to create new dataset from the outputs of previous run, transfer it to /kaggle/working in new session to ensure previous progress is saved and model continues training where it left off. Finally when fully trained model, downloaded the output_model folder containing model.

5. Novel_Ingredient_Generator.ipynb: 
    Generates random list of ingredients provided the cuisine name for a recipe. The ingredient list length is variable, dependent on observed lenghts probabilities for that cuisine. The ingredient lists contains an apt amount of unique and non-unique ingredients.

6. Model_Generation.ipynb: 
    Ingredient list from previous code can be fetched and pasted here in prompt variable. Then the code can be run to generate a recipe from those ingredients. Also used this file to generate test_dataset recipes for evaluation.

7. Metric_Based_model_Testing.ipynb: 
    Calculates Bleu, Meteor, BERTScore over test_dataset. Bleu score and meteor score are less suitable for task of recipe generation as bleu-score does exact token, order matching but task like recipe generation requires metric to be flexible with this. Meteor score is also less suitable as all it does over bleu is account for synonyms, word order, stemming of words but recipe generation involves very rich text generation and Meteor score may not be enough. BERTScore is the best score as it compares the semantic similarity between generated and reference text using embeddings from BERT. This allows it to understand and compare meaning/semantics, not just surface level similarity. BERTScore achieved: 0.93 out of 1. Showing that model generates very good recipes which are similar in meaning to the actual recipes in test_dataset.

8. Novel_Recipe_Generation_Cuisine_Based.ipynb:
    Combines 5,6 .ipynbs. When run, it just asks for cuisine name and in the end generates a recipe of that cuisine from scratch. Saves the generated recipe in output_novel_recipe.txt in unformatted manner.

9. Post_Processing.ipynb: 
    Converts unformatted output_novel_recipe.txt to human readable form and makes it presentable. Stores results in output_novel_recipe_formatted.txt.
