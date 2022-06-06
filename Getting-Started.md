First make sure you have Python 3.8+ and SageMath 9.6(ish)+ installed.

Then (with internet access) run the following to install CheckIt 0.2.0beta0.

```
python -m pip install --upgrade pip
python -m pip install checkit-dashboard==0.2.0b0
```

Then you can create your new bank as follows.

```
python -m checkit my-great-bank
```

This creates a new folder `my-great-bank` that has all the minimal files to get started authoring. Open the Jupyter notebook `dashboard.ipynb` to use the dashboard.

Use the [Demo Bank](https://github.com/StevenClontz/checkit/tree/main/demo-bank) as an example of how to use various features.