## `show_text(chapter, dialog, start_at)` 

The main mehtod of SMRT. The arguments `chapter` and `dialog` are required, while `start_at` is optional.
SMRT will display all the texts in a dialog, at index `start_at`(defaults to 0) or do nothing if the chapter or dialog doesn't exist in the language file specified.

It also can display a message that is not available on the language file, for that, use "single_text" as the chapter argument and write the text in the dialog argument.
## Examples:
Using the following language file:
```json
{"intro":{"friend_talk":[{"face_position":0, "beep_pitch":1, "answers":[], "beep":true, "text":"Hey sport! How is it going?\nHave you heard about that generic legend that will make you go adventuring?", "enable_question":false, "frame_position":2, "typewriter":true, "typewriter_speed":0.05, "face_frame":1}, {"face_position":0, "beep_pitch":1, "answers":[], "beep":true, "text":"I wouldn't go there if I were you.\nIt is [color=#EE0000]DEADLY[/color]!", "enable_question":false, "frame_position":2, "typewriter":true, "typewriter_speed":0.05, "face_frame":1}, {"face_position":0, "beep_pitch":1, "answers":[], "beep":true, "text":"Don't believe me? Just ask [color=#000080] Will[/color], he went there a couple of times and each time he lost a limb.", "enable_question":false, "frame_position":2, "typewriter":true, "typewriter_speed":0.05, "face_frame":1}, {"face_position":0, "beep_pitch":1, "answers":["Of course, I am fearless!", "No way."], "beep":true, "text":"Are you really going?", "enable_question":true, "frame_position":1, "typewriter":true, "typewriter_speed":0.05, "face_frame":1}, {"answers":[], "beep_pitch":1, "face_position":0, "beep":true, "text":"That's so like you sport! buwahahahahaha!", "enable_question":false, "typewriter_speed":0.05, "typewriter":true, "frame_position":2, "face_frame":1}], "friend_talk_positive":[{"face_position":0, "beep_pitch":1, "answers":[], "beep":true, "text":"Oh, YOU are FEARLESS? \nHahaha, ok...", "enable_question":false, "frame_position":2, "typewriter":true, "typewriter_speed":0.05, "face_frame":1}], "that_guy_talk":[{"answers":[], "beep_pitch":1, "face_position":0, "beep":true, "text":"I don't talk with punny men...\nScram!", "enable_question":false, "typewriter_speed":0.05, "typewriter":true, "frame_position":2, "face_frame":1}], "great_adventure":[{"answers":[], "beep_pitch":1, "face_position":0, "beep":true, "text":"And a wonderful adventure began for him...", "enable_question":false, "typewriter_speed":0.05, "typewriter":true, "frame_position":1, "face_frame":1}, {"answers":[], "beep_pitch":1, "face_position":0, "beep":true, "text":"He fought strong enemies...", "enable_question":false, "typewriter_speed":0.05, "typewriter":true, "frame_position":1, "face_frame":1}, {"answers":[], "beep_pitch":1, "face_position":0, "beep":true, "text":"Roaming the land on an epic journey", "enable_question":false, "typewriter_speed":0.05, "typewriter":true, "frame_position":1, "face_frame":1}, {"answers":[], "beep_pitch":1, "face_position":0, "beep":true, "text":"Making a name for himself...", "enable_question":false, "typewriter_speed":0.05, "typewriter":true, "frame_position":1, "face_frame":1}, {"answers":[], "beep_pitch":1, "face_position":0, "beep":true, "text":"But we won't see it here...", "enable_question":false, "typewriter_speed":0.05, "typewriter":true, "frame_position":2, "face_frame":1}]}, "after_going_there":{"friend_talk":[{"face_position":0, "beep_pitch":1, "answers":[], "beep":true, "text":"I can't believe you went there and you still got your limbs!", "enable_question":false, "frame_position":2, "typewriter":true, "typewriter_speed":0.05, "face_frame":1}, {"face_position":0, "beep_pitch":1, "answers":[], "beep":true, "text":"I'm impressed.", "enable_question":false, "frame_position":2, "typewriter":true, "typewriter_speed":0.05, "face_frame":1}], "that_guy_talk":[{"answers":[], "beep_pitch":1, "face_position":0, "beep":true, "text":"DUDE!", "enable_question":false, "typewriter_speed":0.05, "typewriter":true, "frame_position":2, "face_frame":1}, {"answers":[], "beep_pitch":1, "face_position":0, "beep":true, "text":"DUDE!", "enable_question":false, "typewriter_speed":0.05, "typewriter":true, "frame_position":1, "face_frame":1}, {"answers":[], "beep_pitch":1, "face_position":0, "beep":true, "text":"DUDE!", "enable_question":false, "typewriter_speed":0.05, "typewriter":true, "frame_position":0, "face_frame":1}, {"answers":[], "beep_pitch":1, "face_position":0, "beep":true, "text":"You're SO COOL!", "enable_question":false, "typewriter_speed":0.05, "typewriter":true, "frame_position":2, "face_frame":1}, {"answers":[], "beep_pitch":1, "face_position":0, "beep":true, "text":"LET ME BE YOUR FRIEND!", "enable_question":false, "typewriter_speed":0.05, "typewriter":true, "frame_position":2, "face_frame":1}]}}
```
* `show_text("intro","friend_talk")`
Will start the dialog from the first text in `friend_talk`: `"Hey sport! How is it going?\nHave you heard about that generic legend that will make you go adventuring?"` all the way to `"That's so like you sport! buwahahahahaha!"`

* `show_text("single_text", "Hello there! Itza me, MARIO!")`


## `stop()` 

Forces SMRT to close whatever it is doing. It needs a frame before it is completely closed, so it is advised to use `yield(get_tree(), "idle_frame")` before making another call to it.

## Signals

### dialog_control(info)
 
By far the most important, it is fired whenever it finishes displaying a single text. The parameter passed is a dictionary with the following info:

```
answer: if a question was answered, it will give the index of the button selected, otherwise it is null
chapter: the chapter playing
dialog: the dialog
last_text_index: the index of the last text
total_text: the number of texts in the current dialog	
```
If the player has answered a question, dialog_control is fired optionaly a second time on the same loop, passing the id of the answer selected.

### finished

Fired when an entire dialog finishes(not just a single text box)
