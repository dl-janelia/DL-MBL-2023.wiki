### `DL-MBL-2023` Repository

This main `DL-MBL-2023` repository is a "super repository", holding each individual exercise as a git submodule. It should not hold any files related to the exercises itself, but rather pointers to a specific version of an exercise repository. This allows us to keep track of previous editions of the course. This also means that you can freely change the individual exercise repositories (and even replace them completely), as no previous edition of the course will be affected.

- **Exercise Repository**: `boot`, `intro_dl`, `intro_ml`, etc. Those are the repositories for the individual exercises.
- **Super Repository**: `DL-MBL-2021`, `DL-MBL-2022`, etc. This is a collection of references to specific versions of the exercises used in that year.

You can work on your specific exercise directly in the submodule (e.g., [this repository](https://github.com/dlmbl/intro_dl) for the Intro to DL exercise). You don't even have to check out this super repository for that.

Once you are happy with your exercise, **push your changes to the master branch of the exercise** (i.e., `git push` from the exercise repository).

Once the exercise is updated, include it into this super repository:

1. If you haven't initialized the submodule before, run `git submodule update --init <exercise-dir>`
2. Changing into the exercise subdirectory (e.g., `cd 02_intro_dl`).
2. Check out the version of the exercise you want (e.g., `git checkout main; git pull`). This should be the version you pushed earlier.
3. Return to the super repository (`cd ..`).
4. Update the pointer to the exercise (e.g., `git add 02_intro_dl; git commit -m 'Update exercise 2'`)

The following applies to individual exercises, i.e., the submodules.

### Exercise Files

Each exercise should contain at least four files:

- `README.md` contains very short setup instructions. Instruct students to run the setup script and then to run `jupyter lab` from the base environment.
- `exercise.ipynb` is the exercise as a `jupyter` notebook. It should contain everything needed to understand and run the exercise.
- `solution.ipynb` is the same as `exercise.ipynb`, but contains the solution.
- `setup.sh` is a bash script to run all setup tasks needed to use the notebook, e.g. create environment, pip installs, data download, data extraction, etc. Please comment the script so that students can understand what you did. Additionally the first cell of your notebook should recap what happened in the setup script.
    - Reactivate base environment at the end of the script so that students are prepared to run `jupyter lab` to start the exercise

We have set up an [example repo](https://github.com/dlmbl/example-exercise) with the minimal files you need for your exercise.

Feel free to commit additional material to the exercise repositories, for example the lecture slides that accompany the exercise.

### Data availability

- Bucket on S3 to contain all course related datasets for stable access

### Environment

- Use `mamba` instead of `conda` so that environment setup goes faster.
- Name your environment the same way as the exercise (e.g. `02_intro_dl`). If you have multiple environments, please use this as a prefix (e.g. `02_intro_dl_part_1`)
- Install `ipykernel` so that the kernel can be used in `jupyterlab`
- All exercises will run out of `jupyterlab` using `nb_conda_kernals` to switch between environments
- Start each notebook with instructions of which kernel to use and color this cell in red (alert-danger)
    - e.g. Switch to the `09_knowledge_extraction` environment.

### How to write your notebooks

These are our recommendations for a workflow for writing exercise notebooks, but they are in no way required.

Write your solution in a python file, e.g. `solution.py` using one of the [formats](https://jupytext.readthedocs.io/en/latest/formats.html#notebooks-as-scripts) that `jupytext` supports for notebooks 

Solution cells are tagged with “solution” so that they can selectively be removed later in order to generate the exercise notebook

Convert your `solution.py` file to a notebook using `jupytext`

Generate the exercise version of the notebook using `nbconvert` to clear outputs and remove “solution” cells

Check out the [example repo](https://github.com/dlmbl/example-exercise) that contains bash scripts to execute this workflow.

### Guidelines

Start each notebook with a brief abstract summarizing the learning objectives of the notebook.

Based on previous feedback, exercises should have well defined "checkpoints". At those checkpoints, we will walk the students through the solution up to this checkpoint. This ensures that everyone will be on the same page and we can discuss the solution and potential problems until this point. Please mark checkpoints with a green alert-block, and write out a short summary of what they should have learned so far.

It is highly recommended to split the exercise into parts, corresponding to the checkpoints. Use the notebook's markdown to create sections and subsections. Make sure to have at least one checkpoint per hour of exercise.

Tasks for the students should be clearly stated. Please number the tasks so that we can easily refer to them. Tasks should be in a blue alert-block, and have something *explicit* for the students to do. You can make use of sub-titles and general markdown for explaining things, including hints and links to documentations.

As a general rule, clear the cells of the notebook before committing it to the exercise repository. For the solution notebook, you might include executed cells, as long as they do not contain too much data (please don't commit several pages of images, for example). Never commit executed cells that failed with an exception (e.g., because code is missing that the students have to fill in).

Make sure to use actual function names in your hints (e.g. `nn.CrossEntropyLoss` rather than `cross entropy`), and do not be afraid to give many hints!

### Programming Tasks

Do not ask students to write their own plotting code. Feel free to give them a function that they can call and simply change the input image.

For the programming tasks, make sure the students have all the information available to solve it. If they have to use a particular library (e.g., `torch`), please point them to the relevant documentation. Please be mindful about the libraries or frameworks the students need to know to solve the task. Libraries like `torch`, `jax`, `numpy`, or `skimage` are fair. However, a custom library that will likely not be used by the students after the course should not be part of a programming exercise. It is okay to use it in your exercise, but the students should not have to learn how to extend it in order to finish the exercise.

Please provide some scaffolding for the programming task, for example:

```python
def load_image(path):
    '''Return a `numpy` array containing the image given at `path`.'''

    # TODO: insert your solution here!
    pass

```

### Parameter Exploration Tasks

For parameter exploration tasks, each parameter should be clearly described. Give the students some intuition about what the parameter changes and what to expect.

### Style Guide

Use alert blocks to add color into your notebooks. 

- Checkpoints: alert-success = green
- Tasks: alert-info = blue
- Questions: alert-warning = yellow
- Important instructions (e.g. setting the kernel): alert-danger = red

```html
<div class="alert alert-success">
Blah blah blah
</div>
```

See this [notebook](https://github.com/dlmbl/example-exercise/blob/main/exercise.ipynb) for examples of how to use colored cells.

Fun extra reading: [Make Your Notebooks Look Better](https://www.kaggle.com/code/alejopaullier/make-your-notebooks-look-better)