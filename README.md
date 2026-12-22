# SMS Spam Classification

A text-classification demo with entirely invented message templates. It holds out whole phrase families to avoid counting small variations of the same template as independent evidence. No phone data are used.

This is a fresh implementation of the project idea, not a copy of the earlier tutorial or Kaggle code. The notebook generates its own demo inputs, and any reported scores describe that demo only.

## Run locally

```sh
python -m pip install notebook pandas scikit-learn
jupyter notebook sms-spam-classifier-reimplementation.ipynb
```

Run the cells from top to bottom. No data download, saved output, or credentials are included.
