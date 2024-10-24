## Coding style
Generally speaking, code should follow [PEP-8](https://peps.python.org/pep-0008/), [PEP-20](https://peps.python.org/pep-0020/), and [PEP-257](https://peps.python.org/pep-0257/). Keep the following in mind:

> A style guide is about consistency. Consistency with this style guide is important. Consistency within a project is more important. Consistency within one module or function is the most important.
>
> However, know when to be inconsistent – sometimes style guide recommendations just aren’t applicable. When in doubt, use your best judgment. Look at other examples and decide what looks best. And don’t hesitate to ask!

For example, PEP-8 dictates lines should be < 80 characters. As long as you are consistent, increasing this is perfectly reasonable. 88, 100, and 120 are common choices.

### Code formatters
ArcGIS Pro ships with [black](https://black.readthedocs.io/en/stable/index.html). The first time you run `black` on a legacy code base, it can be off-putting because it (potentially) rewrote a significant amount of your code. However, once you become familiar with it and start adopting it, it makes all the code you write anywhere very consistent -- no more manual font-fussing whitespace.

Here are reasonable settings (create a `pyproject.toml` file in your root). As above, tweak this to your liking, but this will enforce the consistency.
```toml
[tool.black]
line-length = 120
target-version = ['py39']
include = '\.pyt?$'
skip-string-normalization = false
```

The various IDEs below have plugins that can automatically run black for you so you don't have to remember to run it before committing your changes. 

If you want to run it manually, open a python command prompt and `black` will be on your path:
```cmd
(arcgispro-py3) C:\arcgis\bin\Python\envs\arcgispro-py3>black --version
black, 23.10.1 (compiled: no)
Python (CPython) 3.9.18
```


## Geoprocessing tools
[GP Tool Central](http://devinfo/Program%20Groups/ArcGIS%20Desktop/Analysis/GPToolCentral/Pages/default.aspx)


## ArcGIS Notebooks
Notebooks should follow the coding style already mentioned above (PEP-8, PEP-20, PEP-257) within each cell. Other general guidelines:  
- Use Headings and Markdown in the first cell to explain what the notebook does and what the user can expect.  
- Variables to be configured by the user should be in one obvious location, preferably in their own cell.
- Use [ipywidgets](https://ipywidgets.readthedocs.io/en/stable/) where appropriate to create a UI experience.
- Use [code hiding logic](https://devtopia.esri.com/WebGIS/solution-items/blob/523f662784804de41cca1e91afb07afa949ef7c6/templates/Notebook/Extend%20Overhead%20Schema-33567731f8224eba929feb7222be9c49/cell_data/cell001.py#L24-L26) to hide code the user does not need to see.

Notebook Helpful Links:  
- [Getting started with notebooks](https://doc.arcgis.com/en/arcgis-online/get-started/components-of-the-notebook-editor.htm)  
- [Specify the runtime of a notebook](https://doc.arcgis.com/en/arcgis-online/create-maps/specify-the-runtime-of-a-notebook.htm)


## Integrated Development Environment
At the end of the day, the IDE you settle on is completely up to you. We all have our opinions, preferences, etc. These are popular ones:
- [PyCharm](https://www.jetbrains.com/pycharm)
  - There is a feature-rich free version if you want to try, should get Professional if you choose this long term
- [VSCode](https://code.visualstudio.com/)
  - Great if you do more than python, very lightweight, extensible
- [VisualStudio](https://visualstudio.microsoft.com/vs/features/python/)
  - Esri has site licenses for VS as this is the dominant IDE for Pro C++ development

## GP Toolbox
- If a GP tool is to be provided with a solution, it should be provided as an ATBX
- A builder submodule is located at https://devtopia.esri.com/paul8192/atbx to simplify the design and code management