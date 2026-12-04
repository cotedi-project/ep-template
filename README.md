# ep-template

Template Repository for CoTedi EPs

## Overview 

Include a short overview of this EP.

Note that this README file is for your Git Repository and will not be included on the web-site.

## Usage

Include a short overview how this Repository should be used.

- Make sure that you include all relevant information in the metadata.yaml file.
- Include a Teaser Image for your EP. This must be named "EP-image.png" or "EP-image.jpg

## Organisation

This EP has three main files: 

- `programm.yaml` - this contains the organisation of the EP. This is used on the landing
   page of the EP
- `_layout` - a folder containing the rendering instruction of the EP.
- `resources` - additional resources provided to students
- `activities` - (optional) folder for separate activity descriptions

### The `programm.yaml` file

The `programm.yaml` file is an formal description of the educational flow. 

The basic outline is as following: 

```yaml
license: https://creativecommons.org/licenses/by-sa/4.0/
data:
  title: Program Title
  description: |
    a short description of the program. 
  age-group:
     min: 9
     max: 13
  grade: Primary School 
  language: ES 
  context: classroom 
  type: unplugged
  resources: 
    - primary resources used in the program
  objectives: 
    - list of learning objectives 
activities: 
  - activity-template
  - other-nonexisting-activity
  - ounl-ep1/activity-0001
variants: 
  - learning activites
  - or transitional activities
```

The `license` filed contains a reference to the license for using, modifying, and sharing the 
program. By default we use the [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) license.
If you like to open or constrain your program, you must change the URL in the program *and* the content
of the `LICENSE` file. 

The `data` section contains some metadata of the program. This will be used 
on the cotedi homepage. This section contains the following fields: 

- `age-group` - suitable age range of the program. This has two subfields `min` and `max` to mark the range. 
- `context` - context of the program, the primary context of implementing the program. `classroom` for
  regular activities. `computer lab` for structured computer exercises, `lab` for science lab activities,
  `field trip` for field trips
- `description` - contains a short description about the program.
- `grade` - school grade or `out-of-school` for informal or `open youth training` for non-formal activities.
- `language` - the language or list of languages the program is available in.
- `objectives` - core learning objectives of the program.
- `resources` - list of primary resources used by the program.
- `title` - holds the program's title
- `type` - primary type of the activity can be of `plugged`, `unplugged`, `augmented` or `hybrid`.

The `activities` section contains the primary activity flow. This section contains a list of activity
descriptions in the sequence of implementing in the program. 

The `variants` section contains a list of activity variants of activities in the main activity flow. 
These activity are cross referenced by the primary activity of the program. 

### Activity Descriptions in an EP 

EPs are complex worked out educational designs to be used in classrooms. For some of 
these designs it can be useful to organize the activities separately.

Each alternative consists of the following elements:

```yaml
id: short_name_or_id_of_the_activity
lang: ES
type: learning
educational-type: event type 
technology-type: plugged
task: |
   description of the primary task (typically performed by the students)
supporting-task: |
   description of the support actions performed by the teachers to support the students
interaction-mode: class
agency: teacher 
outcomes: |
   optional description of the expected learning outcomes of that activity
assessment: |
   optional description of assessing the student performance for providing feedback 
duration: 15m 
diversity-focus: none 
variants:
  - id_to_alternative_activities
  - id_to_other_alternative_activity
resources:
  - type: file
    name: name of the resource (optional)
    id: file_name
  - type: tool
    name: name of the tool
    id: link to the tool (optional)
```

| option | required | description |
| --- | --- | --- |
| `id` | 👍 | To be used for cross references. Required for inline activities. If each activity is stored in a file, then the filename is used. | 
| `lang` | | Language this activity. If missing assume lang from `metadata.yaml` |
| `type` | | Type of activity. Possible values are `learning` or `transition`. If not provided, you describe a learning activity. |
| `educational-type` | | For learning activities the 8LE Model: possible values are: Create, Discuss, Receive, Imitate, Practice, Explore, Experiment, Reflect. For transitional activities: `inform`, `group`, `transfer`, `choose`, `respond` (with feedback) |
| `technology-type` | 👍 | Either of `plugged` (with computer and internet), `unplugged` (digital tools at all), `augmented` (use digital tools, but without screens or internet) |
| `task` | 👍 | Description of the learning task to be performed by the primary role of an activity |
| `supporting-task` | 👍 | Description of the support actions performed by the teachers to support the primary role |
| `interaction-mode` | | Either of `class`, `group`, `single`. if missing: `class` |
| `agency` | | Either of `teacher` or `learner`. Flips the role of the learning activity. If missing assume `teacher` |
| `outcomes` | | Optional description of the expected learning outcomes.  |
| `assessment` | | Optional description of assessing the student performance for providing feedback or grading |
| `duration` | | Duration of the activity in minutes.  | 
| `diversity-focus` | | either of `none`, `hearing`, `seeing`, `mobility`, `cognition`, `language` (to be used with variants). If missing assume `none`. If multiple diversity aspects are addressed, then use a list with each focus considered. |
| `variants` | | list of activity variants for different diversity requirements. |
| `resources` | | references to be used as learning resources (link to files in `resources` or tools) |

### Cross referencing activities

For reusing activities, you can cross reference them in the program or in the variants of the activity. 

In the program either include the activity in full, or use the option `idref` for cross references. 

Activity references work as following.

- A plain id-reference consists of the ID without any slashes (e.g., `my-fancy-activity`). A plain id-reference needs to be found in the same repository. 
- If a id-reference contains one slash (e.g., `ep-zhaw-01/activity-01`) then it is assumed that the id is found in another CoTEDI repo.
- If an id-reference contains two slashes (e.g., `dxiai/ep-dxi/matrix-activity` then it is assumed that the id is listed in another repository on GitHub (here `dxiai/ep-dxi`).

Activities are always stored as following: 
- In the program file under `activities` or `variants`
- In the folder `activities`.

Activities in the `variants` section are not listed in the standard program description, but are only available through cross-referencing. 

### Difference between learning activities and transitional activities

Learning activities are the core of any educational program. This is what teachers do with their 
students in order to guide them towards the learning objectives. 

However, most educational programs are long running. This means teachers must transition between the 
learning activities in order to create the full learning experience. 
This includes 
- Organizing groups
- Making choices between options, typically done by voting (see Section Choice Activities)
- Informing students about organizational aspects (like homework 😱 or handing out material)
- Transferring to a different setting or room (which tends to take a lot of time)
- Responding to the students (e.g. providing feedback, summarizing the day).

Often such transitional activities drain time from the learning experience. Therefore they should be considered. 

A transitional activity requires the following options in the activity description: 

- `id`
- `lang` (if multilingual)
- `educational-type` with one of the transitional types.
- `task`
- `resources`

All other options are ignored. 

## Choice activities

The format allows to integrate basic choices. This allows learners to choose between different activities that then run in parallel.

For such branching, there is a task description **and** a set of variant activities to choose from. These variant activities would be normally placed in the `variants` section of the program. 

