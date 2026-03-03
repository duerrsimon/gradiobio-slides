---
# You can also start simply with 'default'
theme: default
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background:
# some information about your slides (markdown enabled)
title: GradioBio
info: |
  Fair web apps for protein design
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

![](/gradio-bio-logo.svg){style="padding:0 100px"}

<div class="w-1/3">

# GradioBio {style="opacity:0"}

Protein Design Workflows Meeting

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

  <div class="mt-4 inline-block px-3 py-1 rounded border border-red-300 bg-red-50 text-red-700 text-sm font-semibold">⚠ COI: AdaptyvBio</div>

  Project funded by [![](/assets/Vector-Foresight-Logo-dark-blue.svg)Foresight](https://foresight.org/)
</div>
</div>

</div>
</div>


<!--
The last comment block of each slide will be treated as slide notes. It will be visible and editable in Presenter Mode along with the slide. [Read more in the docs](https://sli.dev/guide/syntax.html#notes)
-->


---
layout: center
class: text-center
---

# (mostly) no pipelines today


---
transition: fade-out
---


<iframe src="https://simonduerr-proteinmpnn.hf.space" style="  transform: scale(0.71);
  transform-origin: 0 0;
  width: 150.33%;
  height: 150.33%;"> </iframe>



---

# Topics

- **Intro** - How do people interact with AI models?  
- **Existing landscape** - What is out there?
- **Challenges to solve** 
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
class: text-left
---

# How do people interact with AI models?

<div class="grid grid-cols-2 gap-6 mt-4">
  <div class="">

  ![alt text](/image-15.png)
  
  </div>
  <div class="">

  ![](/image-14.png)
  
  </div>
</div>


<span class="text-center text-2xl text-indigo-900 block mt-4" v-click>
Most users interact with models running in a cloud. 
</span> 

---
class: text-center
---

# How do you build general AI applications?

Using APIs

![](/image-8.png){width=80% style="margin:0 auto"}


---

## And in our field? 
<div class="flex gap-8">
<div class="flex-1">

## Many API Providers

- Tamarind
- OpenBio
- Superbio
- ariax
- levitate
- latch.bio
- Samson 
- salt.ai
- 310.ai
- biolm
- neurosnap
- ...

</div>
<div class="flex-1">

## BioModals

<div class="w-[140%] h-[140%] origin-top-left" style="transform: scale(0.71);">
  <iframe src="https://github.com/hgbrian/biomodals" width="100%" height="100%"></iframe>
</div>

</div>
</div>

<span v-click>**Academics usually use subsidized academic compute so can't use these platforms**</span>


---
---

## Agentic skills 

<div class="w-[140%] h-[140%] origin-top-left" style="transform: scale(0.71);">
  <iframe src="https://proteinbase.com/protein-design-skills" width="100%" height="100%"></iframe>
</div>



<!-- ## Compute platforms

![](/Gemini_Generated_Image_6lp5qh6lp5qh6lp5.png) -->



---
layout: center
---

# Challenges to solve

<div class="text-2xl">

- How to make models talk to each other? 
- How to make models portable and resistant to time?
- How to make models usable by agents?
- How to get people to adopt this?

</div>

---
layout: center
class: text-center
---

## Where we kinda are

![](/image-10.png)

---
layout: center
class: text-center
---

## Where we kinda want to go

<img src="/image-11.png" class="h-96" />


---

## Orchestrator-based Pipeline

<PipelineOrchestrator />




--- 

## Current pipelines: Nextflow

Works great but takes time investment.
  
<img src="/image-12.png" class="w-100% h-auto" />



---

## The other extreme: Colab

Define your input using: 

```
# @title String fields
text = 'value' # @param {type:"string"}
```

<span v-click> Requires maintenance because google changes the environment from time to time.  </span>

<img src="/assets/colabfold.png" v-click>


---
layout: center
---

# My opiniated answers

<div class="text-2xl">

- How to make models talk to each other? <span class="text-blue-600" v-click>API + shared input/output format</span>
- How to make models portable and resistant to time? <span class="text-blue-600" v-click>containerization</span>
- How to make models usable by machines? <span class="text-blue-600" v-click>MCP via API</span>
- How to get people to adopt this? <span class="text-blue-600" v-click>Little overhead</span>

</div>

---

## Sweet Spot: Gradio in a Docker container

<img src="/assets/Figure.png" class="h-full w-auto mx-auto" />

Each model is independant and runs in its own container. 
Models can communicate with each other using API 



---
layout: center
class: text-center 
---

## Enter
<br>
<img src="/gradio-bio-logo.svg" class="w-1/2 mx-auto"/>

<span class="inline-block px-4 py-1 rounded-full bg-amber-100 border border-amber-300 text-amber-800 text-sm font-semibold tracking-wide uppercase">Work in Progress</span>
---
---

# Basis: Gradio

A library to create web applications from Python. 

<div class="grid grid-cols-2 gap-6 mt-4">
  <div class="">

```python {*|8-14|11|12|3-6}
import gradio as gr
from gradio_molecule3d import Molecule3D
def predict(sequence):
    # do anything you want here
    structure_path = run_structurepred(sequence)
    return structure_path

with gr.Blocks() as demo:
    gr.Markdown("Structure Prediction")
    inp = gr.Textbox(placeholder="SEQVENCE")
    out = Molecule3D()
    btn = gr.Button("Run")
    btn.click(fn=predict, inputs=inp, outputs=out)

demo.launch()
```
</div>
<div >
<img src="/image-16.png" class="h-3/4 mx-auto" />
</div>
</div>
Other alternatives: Streamlit (REST API WIP and extra configuration), Shiny (clunky setup and no API), Flask (more advanced webserver).




---
---

# Automatic API


```
pip install gradio_client  # JavaScript or cUrl also possible
```

```python {3|4-7|all}
from gradio_client import Client

client = Client("https://username-repo.hf.space/") # localhost:7860
result = client.predict(
  input_sequence="MPNNPROTEINDLNK",
  api_name="/predict"
)
print(result) # file you can interact with.
```

Supports streaming output, queuing, concurrency 

Apache 2.0 licensed 

In whatever application (e.g NextFlow, RosettaLink) interact with the model using the API.

---
---

## API Recorder

<img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/gradio-guides/api-recorder.gif" class="w-auto h-full pb-10 mx-auto" />




---
---

# Ultra portable and discoverable 

A gradio app runs inside Google Colab, locally, on your server infrastructure.

You can host your app on HuggingFace for free and users can try it. 

<div class="relative w-1/2 mx-auto">
  <img src="/image-4.png" class="w-full" />
  <div class="absolute bottom-4 top-32 left-1/2 -translate-x-1/2 w-3/5 h-32 rounded-full border-4 border-red-500 bg-transparent" v-click></div>
</div>

<div class="text-center mt-10 text-blue-600"> <a href="https://huggingface.com">huggingface.com</a> </div>

<div v-click> 
```bash
docker run -it -p 7860:7860 --platform=linux/amd64 --gpus all registry.hf.space/simonduerr-proteinmpnn:latest 
```
</div>

---
---

# Public link sharing

Gradio has a native tunneling feature so that you can communicate across firewalls.

![](/image-9.png)

`app.launch(share=True)`

---
---
# Special input components for Protein Design

<div class="grid grid-cols-2 gap-6 mt-8">

<div class="border border-gray-200 rounded-lg p-4 bg-white shadow-sm">
  <div class="text-2xl mb-2">🧬</div>
  <div class="font-bold text-base mb-1">Molecule3D</div>
  <div class="text-xs text-gray-500">Interactive 3D molecular viewer for PDB/CIF structures with support for selections</div>
</div>

<div class="border border-gray-200 rounded-lg p-4 bg-white shadow-sm">
  <div class="text-2xl mb-2">🔗</div>
  <div class="font-bold text-base mb-1">CofoldingInput</div>
  <div class="text-xs text-gray-500">Multi-chain input for cofolding with proteins, ligands, DNA/RNA and contacts</div>
</div>

<div class="border border-gray-200 rounded-lg p-4 bg-white shadow-sm">
  <div class="text-2xl mb-2">🧩</div>
  <div class="font-bold text-base mb-1">ContigInput</div>
  <div class="text-xs text-gray-500">Contig specification for backbone generation</div>
</div>

<div class="border border-gray-200 rounded-lg p-4 bg-white shadow-sm">
  <div class="text-2xl mb-2">🔤</div>
  <div class="font-bold text-base mb-1">SequenceInput</div>
  <div class="text-xs text-gray-500">Amino acid sequence input with validation and visualization</div>
</div>

</div>

---
---
## GradioBio Molecule3D 

<div class="flex gap-8">
<div class="flex-1">
```
pip install gradio_molecule3d
```

- Mol* viewer
- AlphaFold, Hydrophobicity viewer and some default styles
- Easy API for setting up custom visualizations
- PDB, CIF, Biotite input

```
reps =    [
    {
      "model": 0,
      "chain": "A",
      "style": "cartoon",
      "color": "hydrophobicity",
    }
  ]
```


<span class="inline-block px-4 py-1 rounded-full bg-amber-100 border border-amber-300 text-amber-800 text-sm font-semibold tracking-wide uppercase">will be released soon</span>

</div>
<div class="flex-1">
<video autoplay muted loop class="w-[140%] transform scale-125 h-auto">
<source src="/assets/gradio_molecule3d.mp4"  />
</video>


</div>
</div>

---
---

# GradioBio CofoldingInput





<div class="flex gap-8 items-center">
<div class="flex-1">
```
pip install gradio_cofoldinginput
```

Unified interface to set up (Co)folding (AF2, AF3, Boltz, Chai-1) inputs and specify contacts. 

- Import from Bioassemblies
- Set up protein, DNA, Small molecule inputs 
- extensible with custom fields
- MSA/single sequence switcher

</div>
<div class="flex-1">
<video autoplay muted loop class="ml-2 w-[140%] transform scale-125 h-auto">
<source src="/assets/gradio_cofoldinginput.mp4"  />
</video>
</div>
</div>

<span class="inline-block px-4 py-1 rounded-full bg-amber-100 border border-amber-300 text-amber-800 text-sm font-semibold tracking-wide uppercase">will be released soon</span>





---
---

# GradioBio ContigInput


<div class="flex gap-8 items-center">
<div class="flex-1">

```
pip install gradio_contiginput
```

- Helps to set up contig maps
- Validation for total length and contig map segments using input structure as reference

</div>
<div class="flex-1">
<video autoplay muted loop class="ml-2 w-[120%] transform scale-100 h-auto">
<source src="/assets/contig_input.mp4"  />
</video>
</div>
</div>

<span class="inline-block px-4 py-1 rounded-full bg-amber-100 border border-amber-300 text-amber-800 text-sm font-semibold tracking-wide uppercase">will be released soon</span>


---
---

# GradioBio SequenceInput


<div class="flex gap-8 items-center">
<div class="flex-1">

```
pip install gradio_sequenceinput
```

Input/output sequence with annotations. 

</div>
<div class="flex-1">
<video autoplay muted loop class="ml-2 w-[140%] transform scale-100 h-auto">
<source src="/assets/sequence_input.mp4"  />
</video>
</div>
</div>

<span class="inline-block px-4 py-1 rounded-full bg-amber-100 border border-amber-300 text-amber-800 text-sm font-semibold tracking-wide uppercase">will be released soon</span>


---
---

## GradioBio Structure/Pose

A unified text-representation of proteins in a CIF file. 

- Store sequence
- Store coordinates 
- Store parameters from design
- Store provenance (PDB&rarr;RFDiffusion&rarr;ProteinMPNN&rarr;AlphaFold2)
- Store design metrics: pLDDT, PAE etc. 

Kind of like a `Pose` in Rosetta but no methods to modify the structure. 


---
---

## ModelCif 

Reuse the modelcif standard as much as possible

<img src="/image-13.png" class="h-[80%]" />

https://doi.org/10.1016/j.jmb.2023.168021

---
---

# Example: Sequence Design

```python
from gradiobio import Output, SequenceDesignConfig                      

output = (
   Output(sequence="MDEFKLGPRTVANSQYWCHI")      
   .with_name("MPNN Design 1")                                                       
      .add_step("sequence_design", SequenceDesignConfig(                                
          method="proteinmpnn",
          params={"sampling_temp": 0.1, "num_seq_per_target": 8},
      ))
      .with_metrics(proteinmpnn_score=-1.82)
      .save("design_01.cif")
  )
```

---
---

# Example: Binder Design

```python
from gradiobio import Structure, BinderDesignConfig, Residue

Structure.from_file("binder_result.cif")
.with_name("BindCraft Binder v3")
.add_step("binder_design", BinderDesignConfig(
    method="bindcraft",
    params={"target_pdb": "target.pdb", "target_chain": "A", "hotspots": [Residue(chain="A",resid=1)], ...},
))
.with_plddt(local=[92.3, 88.1, 95.0, 91.7, 87.4], step="binder_design")
.with_iptm(0.87, step="binder_design")
.with_pae(
    [[0.5, 1.2, 3.1, 2.0, 1.8],
      [1.3, 0.4, 2.8, 1.9, 2.1],
      [3.0, 2.9, 0.6, 1.5, 3.2],
      [2.1, 1.8, 1.4, 0.5, 2.7],
      [1.9, 2.2, 3.1, 2.6, 0.4]],
    step="binder_design",
)
.save("binder_v3.cif")

```

---
---

## ModelCif in action

<video autoplay muted loop class="ml-2 w-[140%] transform scale-100 h-auto">
<source src="/assets/modelcif_example.mp4"  />
</video>





---
---

<img src="/gradio-bio-logo.svg" class="w-1/5 mx-auto" />

<div class="grid grid-cols-3 gap-8 mt-2">

<div class="border border-gray-200 rounded-lg p-5 bg-white shadow-sm">
  <div class="text-2xl mb-3">🔄</div>
  <div class="font-bold text-base mb-2">Standardized I/O</div>
  <div class="text-sm text-gray-600 mb-3">Unified input components like CofoldingInput that map to different models.</div>
  <div class="text-xs text-gray-400 font-mono leading-relaxed">

  `CofoldingInput` translates to
  
  - `ChaiInput`
  - `BoltzInput`
  - `AF3Input`
  - `ProteinixInput`
  
  </div>
</div>

<div class="border border-gray-200 rounded-lg p-5 bg-white shadow-sm">
  <div class="text-2xl mb-3">🐳</div>
  <div class="font-bold text-base mb-2">Isolated Containers</div>
  <div class="text-sm text-gray-600 mb-3">Each model runs in its own Docker container with a REST API</div>
  <div class="text-xs text-gray-400 font-mono leading-relaxed">

  - Portable 
  - Reproducible
  - Versioned
  
  </div>
  <div class="text-sm mt-2 text-gray-500">
  Single command to use with little skill required.
</div>
</div>

<div class="border border-gray-200 rounded-lg p-5 bg-white shadow-sm">
  <div class="text-2xl mb-3">📋</div>
  <div class="font-bold text-base mb-2">Provenance Tracking</div>
  <div class="text-sm text-gray-600 mb-3">All settings and outputs tracked via CIF files.</div>
  <div class="text-xs text-gray-400 font-mono leading-relaxed">

  - Parameters
  - Metrics
  - Lineage

  </div>
</div>

</div>

Library still in development, please send me your feedback. 

Initial set of methods will be: `ProteinMPNN`, `LigandMPNN`, `RFDiffusion`, `Boltz`, `Chai`, `AF3`, `BindCraft` available on HuggingFace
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

<!-- 


You can use Gradio Spaces (cannot change the underlying Docker image) or Docker spaces with full control. 

In Gradio spaces you use `packages.txt` for `apt-get` installable packages and `requirements.txt` for python packages. 

::right::

<img src="/image-5.png" class="mx-auto" />
 -->