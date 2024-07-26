This page contains the features I am currently working on or am thinking about adding. This includes little enhancements as well. There is also a section which contains features which cannot/will not be added due to limitations of the robot firmware or because they are out of wire-pod's scope.

# Planned Features

* **Continuous conversations**
  - The implementation will be quite janky, but it should be possible! Regular voice requests can't be launched by wire-pod, but wire-pod *can* launch knowledge graph requests. I could give the LLM an extra command for initiating a new request when it wants. He will show the knowledge graph icon on his face, but I could send a placeholder KG response and override his behavior with the SDK.
  - <sup><sub>This is against my personal philosophy.. for me, the appeal of Vector is his animations, sounds, and cohesive character. I don't really like seeing him reduced to just an LLM interface. Sadly, we can't add our own animations, so stuff like this will have to do. Plus, the community seems to be pretty happy with LLM integration.</sub></sup>
* **Lua scripting in custom commands**
  - I'd like to add a new box in the custom command configuration for Lua scripting. I think this'd be a good compromise between the jankiness of executing an external program and the fragility of Go plugins. I already have a prototype working in the lua-scripting branch. I plan to implement quite a few SDK features as Lua commands. The Lua is parsed in pure Go. This would be great if you just want to make Vector say "good morning!" back to you without adding a whole external program
* **Streaming knowledge-graph**
  - Intent-graph was first implemented by DDL, but I overrode it and changed how it works. Now, when the first complete sentence is received from the LLM, it will send a SayText request to the robot via the SDK API. While Vector is saying the sentence, wire-pod has time to get the next sentence. This allows slower, more powerful models to be used while making the initial response seem instantaneous. I think it would be  nice to implement this for knowledge-graph ("I have a question") as well. That still waits for a whole response from the LLM before sending a response back to the robot.
* **A Pi image for wire-pod**
  - This isn't a wire-pod feature, but I thought I'd add it here. I am working on a Raspberry Pi 4/5-specific Linux image which includes wire-pod. It will make the Pi act as its own Wi-Fi access point while also being able to connect to a regular Wi-Fi network. A new WirePod network will appear which Vector will connect to. It has everything configured correctly so there is no reason Vector wouldn't be able to authenticate.

## Planned enhancements

* Interruption of an intent-graph response
  - The LLM (especially the Llama models) might go on for a very long time. I will make wire-pod look at the event stream and cancel an intent-graph response when his touch sensor is touched, and/or when he hears "Hey Vector".
* A better control page
  - More smooth controls (akin to the remote-control.py SDK example)
  - On-page buttons for mobile users
* A better setup experience
  - Something akin to [Rebble's setup guide](https://help.rebble.io/setup/)
  - Step-by-step, customized for each OS and if your bot is unlocked or not

# Things which ***cannot*** be added

* Custom wake words
  - "Hey Vector" recognition is built in to the robot and cannot be changed.
* Longer time before time-out
  - Built in to the robot firmware.
* Ability to run on different ports/with something other than `escapepod.local`
  - Again, this is built in to the robot firmware and cannot be changed. wire-pod does not apply a "custom" firmware to the bot. Custom OTAs are not possible due to code signing. I am just using a DDL Escape Pod OTA which I am taking advantage of. The only differences in this OTA compared to normal Vector software are the server endpoints.



