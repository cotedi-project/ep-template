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

- `metadata.yaml` - this contains the metadata to be displayed on the CoTEDI website
- `programm.yaml` - this contains the organisation of the EP. This is used on the landing
   page of the EP
- `_layout` - a folder containing the rendering instruction of the EP.
- `learning_resources` - additional resources provided to students


### Activities in an EP 

EPs are complex worked out educational designs to be used in classrooms. For some of 
these designs it can be useful to organize the activities separately.

Each alternative consists of the following elements:

```yaml
id: short_name_or_id_of_the_activity 
lang: ES
type: learning
educational-type: event type 
technology-type: plugged
learning-task: |
   description of the learning task performed by the students
supporting-task: |
   description of the support actions performed by the teachers to support the students
interaction-mode: class # or group, single
agency: teacher 
outcomes: |
   optional description of the expected learning outcomes of that activity
assessment: |
   optional description of assessing the student performance for providing feedback 
duration: 15m # planned duration in minutes (optional)
diversity-limitations: none # hearing, seeing, mobility, language, cognition 
diversity-variants:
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
| `educational-type` | | For learning activities the 8LE Model: possible values are: Create, Discuss, Receive, Imitate, Practice, Explore, Experiment, Reflect. For transitional activities: `inform`, `grouping`, `transfer`, `choosing`, `respond` (with feedback) |
| `technology-type` | 👍 | Either of `plugged` (with computer and internet), `unplugged` (digital tools at all), `augmented` (use digital tools, but without screens or internet) |
| `learning-task` | 👍 | Description of the learning task to be performed by the students |
| `supporting-task` | 👍 | Description of the support actions performed by the teachers to support the students |
| `interaction-mode` | | Either of `class`, `group`, `single`. if missing: `class` |
| `agency` | | Either of `teacher` or `learner`. Flips the role of the learning activity. If missing assume `teacher` |
| `outcomes` | | Optional description of the expected learning outcomes.  |
| `assessment` | | Optional description of assessing the student performance for providing feedback or grading |
| `duration` | | Duration of the activity in minutes.  | 
| `diversity-limitations` | | either of `none`, `hearing`, `seeing`, `mobility`, `cognition`, `language` (to be used with variants). If missing assume `none` |
| `diversity-variants` | | list of activity variants for different diversity requirements. |
| `resources` | | references to be used as learning resources (link to files in `resources` or tools) |

### Difference between learning activities and transitional activities

Learning activities are the core of any educational program. This is what teachers do with their 
students in order to guide them towards the learning objectives. 

However, most educational programs are long running. This means teachers must transition between the 
learning activities in order to create the full learning experience. 
This includes 
- Organizing groups
- Making choices between options, typically b voting 
- Informing students about organizational aspects (like homework 😱 or handing out material)
- Transferring to a different setting or room (which tends to take a lot of time)
- Responding to the students (e.g. providing feedback, summarizing the day).

Often such transitional activities drain time from the learning experience. Therefore they should be considered. 

A transitional activity requires the following options in the activity description: 

- `id`
- `lang` (if multilingual)
- `educational-type` with one of the transitional types.
- `supporting-task`
- `resources`

All other options are ignored. 
