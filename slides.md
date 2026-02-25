---
# You can also start simply with 'default'
theme: default
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background:
# some information about your slides (markdown enabled)
title: Gradio Workshop
info: |
  Duild FAIR web apps for science with Gradio and HuggingFace Spaces
# apply unocss classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# take snapshot for each slide in the overview
overviewSnapshots: true
---

<div class="flex justify-end items-center " >

<div class="w-1/3">

# GradioBio

Protein Design Workflows

<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  Press Space for next page <carbon:arrow-right />
</div>


<div class="flex space-x-4 mt-8">

<img src="/assets/simon_duerr_face.jpg"  class="rounded-full w-20 h-20"/>
<div>
  <h6>Simon Dürr</h6>
  <span class="text-sm italic">
  Assistant Professor UAS<br>
  HES-SO Valais-Wallis<br>
  <a href="https://simonduerr.eu" target="_blank">simonduerr.eu</a><br>
  </span>
</div>
</div>

</div>
</div>


<!--
The last comment block of each slide will be treated as slide notes. It will be visible and editable in Presenter Mode along with the slide. [Read more in the docs](https://sli.dev/guide/syntax.html#notes)
-->


---
---

# No pipelines today


---
transition: fade-out
---


<iframe src="https://simonduerr-proteinmpnn.hf.space" style="  transform: scale(0.71);
  transform-origin: 0 0;
  width: 150.33%;
  height: 150.33%;"> </iframe>



---

# Topics


<h3 class="mt-10 mb-4">We will cover</h3>

- **Intro** - How do people interact with AI models?  
- **What are the constraints of our field** 
- **GradioBio** My attempts to solve some of these challenges 

<!--
You can have `style` tag in markdown to override the style for the current page.
Learn more: https://sli.dev/features/slide-scope-style
-->

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>



---
---

# Widely used to build interfaces

In the protein design field we have seen many people using Google Colab. 

<span v-click> Requires maintenance because google changes the environment from time to time. 
Limited User interface. </span>

<img src="/assets/colabfold.png" v-click>

---
class: text-center
---

# How do people interact with AI models? 

- Prompt interface 
- Agent CLI 

Where does the AI model run? 

# How do you build general AI applications?

<!-- ![](image-8.png) -->

## Agentic skills 

<iframe src="https://proteinbase.com/protein-design-skills" width="100%" height="100%"> </iframe>

## BioModals

<iframe src="https://github.com/hgbrian/biomodals" width="100%" height="100%"> </iframe>

## Compute platforms

![](Gemini_Generated_Image_6lp5qh6lp5qh6lp5.png)


# How to build this for protein designers? 


## What are the constraints of our field?

We mostly don't use cloud computing but subsidized academic compute clusters. 

We have a duopoly of users: 
- developers/pure dry lab
- users (wet lab/hybrid background)


## Challenges to solve

- How to make models talk to each other? 
- How to make models portable and resistant to time?
- How to make models usable by machines?
- How to get people to adopt this?

## Where we kinda are

![](image-10.png)

## Where we kinda want to go

![](image-11.png)


## My opiniated answers?

- How to make models talk to each other? <span class="text-blue-600" v-click>API + shared input/output format</span>
- How to make models portable and resistant to time? <span class="text-blue-600" v-click>containerization</span>
- How to make models usable by machines? <span class="text-blue-600" v-click>MCP via API</span>
- How to get people to adopt this? <span class="text-blue-600" v-click>Little overhead</span>

## Apptainer 

Nicely reproducible but quite heavy? 

How to standardize


## Some pipelines presented so far

Amazing work but often tailored to a specific usecase e.g Binder Design. 

## Enter: GradioBio

![](gradio-bio-logo.svg)

---
---

# Basis: Gradio

A library to create web applications from Python. 

Almost as simple as `argparse`. 

Other alternatives: Streamlit (no API), Shiny (clunky setup and no API), Flask (more advanced webserver).

---
---

# Useful features

Gradio runs inside Google Colab, locally, on your local server infrastructure or on HuggingFace Spaces.

<img src="/image-4.png" class="w-2/3 mx-auto" />

<div class="text-center mt-10 text-blue-600"> <a href="https://huggingface.com">huggingface.com</a> </div>


---
---

# Public link sharing

![](image-9.png)

`app.launch(share=True)`

---
---
# Frontend components

```
pip install gradio_molecule3d
```

<video controls autoplay>
<source src="/assets/molecule3d_gradio.mp4"  />
</video>

---
---

# Use Gradio Molecule3D

```python
from gradio_molecule3d import Molecule3D

 reps =    [
    {
      "model": 0,
      "style": "cartoon",
      "color": "whiteCarbon",
      "residue_range": "",
      "around": 0,
      "byres": False,
    },
    {
      "model": 0,
      "chain": "A",
      "resname": "HIS",
      "style": "stick",
      "color": "red"
    }
  ]

with gr.Blocks() as demo:
    inp = Molecule3D(label="Input molecule", reps=reps)

```

---
---

# Gradio Molecule2d

<iframe
	src="https://simonduerr-gradio-molecule2d.hf.space"
	frameborder="0"
	width="850"
	height="450"
></iframe>

---
---

# Other custom components

<img src="/assets/gradio_ccs.png" />


---
---

# Rest API 

```bash
pip install gradio_client
```

```python
from gradio_client import Client, handle_file

client = Client("https://mlsb-strong-docking-baseline.hf.space/")
result = client.predict(
		input_sequence="AAAA",
		input_ligand="CCC",
		input_msa=handle_file('input.msa'),
		input_protein=handle_file('input.pdb'),
		api_name="/predict"
)
print(result)
```

Find API docs for each space at the bottom:
![alt text](/image-2.png)


---
---

# REST API features

- automatic API docs
- supports standard HTTP requests (e.g. `curl`)
- advanced library `gradio_client` for queuing, streaming inputs, callbacks, ...
- session states


---
layout: two-cols
---


You can use Gradio Spaces (cannot change the underlying Docker image) or Docker spaces with full control. 

In Gradio spaces you use `packages.txt` for `apt-get` installable packages and `requirements.txt` for python packages. 

::right::

<img src="/image-5.png" class="mx-auto" />




---
---

# ProteinMPNN Dockerfile

```dockerfile
FROM nvidia/cuda:11.7.1-cudnn8-devel-ubuntu22.04
RUN apt-get update
RUN apt-get install -y python3 python3-pip git wget
 
WORKDIR /code
COPY ./requirements.txt /code/requirements.txt
RUN python3 -m pip install --upgrade pip 

RUN pip install gradio==3.46.0
RUN pip install --no-cache-dir --upgrade -r /code/requirements.txt
RUN useradd -m -u 1000 user
USER user
ENV HOME=/home/user \
    PATH=/home/user/.local/bin:$PATH

WORKDIR $HOME/app
COPY --chown=user . $HOME/app

EXPOSE 7860
ENV GRADIO_SERVER_NAME="0.0.0.0"

CMD ["python3", "app.py"]
```




