---
title: "LED Panels"
github: "https://github.com/6255127/LED-Panels"
description: "Expandable LED panels"
created_at: "2026-11-28"
total_time: "9h 30m"
---

# November 28, 2026: PCB
<!-- fabricate:entry 4099 -->

I always wanted to have Nanoleaf aurora because they just look so cool but its prices are absurd so i decide to create a version of my own which is around 4-5 USD per panel make it drastically cheaper then nano leaf.
.
To start i first made the controller board which uses esp32 c3 mini bcz it is tiny  and still has wifi and also has enough gpios then i used a timer and buck converter bcz i am using a 12v supply and leds (Its easier to get 12V 5A+ supply then 5v 5A+ Supply)and a few fuses as protection and i ma having 4 connectors for power injection (4 panels per injection point)
![](https://fabricate.hackclub-assets.com/e4a6d4a8aa3466aba4b72dc04c503e3d7087317b5af88281a135fcab874b1ba0/image-png/image.png)
i made the PCB around 10*5 cm so i can fit under a panel
![](https://fabricate.hackclub-assets.com/9724088cee63a35e6b78e8d99818cb8f86373ccab3312a483cf94ba30e53ea07/image-png/image.png)
![](https://fabricate.hackclub-assets.com/969d704e7d496c2c9d90062fa8cdd60939e6b21d074f8ea1188c24c2bb97ceac/image-png/image.png)

**Total time spent: 2h**

# November 28, 2026 (entry 2): 3d PANEL Design
<!-- fabricate:entry 4101 -->

Made a very simple panel for the LEDs and i tried to make it as thin as possible .It is made of two parts ; the first one is base which would hold the LED strip on its side and has 2 slot to attach to other panels and the other part is the cover which has a cut-out in front so you can paste any diffuser you want, i am planning to just use Paper, and the cover just fits on top of the base so it looks seamless and no mounting holes 
![](https://fabricate.hackclub-assets.com/d37845e865af53f4eba713a21e4df9dcc47cc0afad96d11f7412dd1a23e9471e/image-png/Screenshot%202026-11-28%20103245.png)
![](https://fabricate.hackclub-assets.com/608a965c5b903236131d63cff73466aefc2faff3a99909fb3c2aa90715b5b571/image-png/Screenshot%202026-11-28%20103304.png)
![](https://fabricate.hackclub-assets.com/482a598c4f6b37b1a579400f46f5f42673240d9fd19a93746108087e6a716490/image-png/Screenshot%202026-11-28%20110950.png)
![](https://fabricate.hackclub-assets.com/6e861c36a9322be6c0e3e071fd646244f508be9b767d790b32ee03ed3f993b37/image-png/Screenshot%202026-11-28%20110959.png)
![](https://fabricate.hackclub-assets.com/0e697f2e979c5cb93416762e1b6f973934b5fef5a43fc0ae0248cc4a681d88d5/image-png/Screenshot%202026-11-28%20111017.png)
The base does have 3 mounting holes but i would most probably using double sided tape

**Total time spent: 1h**

# November 28, 2026 (entry 3): Final Design
<!-- fabricate:entry 4172 -->

I just finished the project specifics and compiled everything in my github repo and decided that the first panel would hold the pcb so i don't need an external enclosure and i would have to just deliver power to it
![](https://fabricate.hackclub-assets.com/b41e354e6be3b098b81a290e131fde6b6b761e76a15fd48315f2f48fada28964/image-png/Screenshot%202026-11-29%20091006.png)
![](https://fabricate.hackclub-assets.com/d6428e0ea52c71becae8ff97e1e11a1f2c376b94f51d6d58266b38dd19636397/image-png/Screenshot%202026-11-29%20091011.png)
for the firmware part i would be using wled as it is easy to use and expand and it offers better connectivity and integration
![](https://fabricate.hackclub-assets.com/fd63c23a13f40d4537280297d1a6992d83c851235fe7c3ab5653d7eb4905e007/image-png/Screenshot%202026-11-29%20085944.png)

**Total time spent: 30m**

# December 8, 2026: PCB Case
<!-- fabricate:entry 5527 -->

Made the case for the PCB and then added d a diffuser but i could don't find any 3d model for my led strip.
I fixed the PCB too power lines are thicker now from 3mm to 4mm and on both sides now
![](https://fabricate.hackclub-assets.com/53df7dcc8659542a10e915b45261a44f7255c7d3e086dfc9761d11323916eadb/image-png/image.png)
![](https://fabricate.hackclub-assets.com/669d3445fda449fa45c1f205f820d0d2614c7193cb113b6302bb727ed862ce33/image-png/image.png)
![](https://fabricate.hackclub-assets.com/d21623ef7762aaa85b8dcc9c164d6ddf0c36a7e0244ebaa5191b09759daa91ac/image-png/Screenshot%202026-12-09%20061151.png)

**Total time spent: 2h**

# December 24, 2026: Fixes
<!-- fabricate:entry 7614 -->

I made some fixes starting with having  proper case for the . I made support for the pcb to rest on so none of the pins interfere with the base and then added 3d model for the leds
![](https://fabricate.hackclub-assets.com/392ff8318efc87e27638eba9142e696e2344a9d38baa13695861a79017ccf222/image-png/Screenshot%202026-12-24%20115322.png)

> NOTE
> the model is not the exact same as the strip i am using but its close enough having 4 pins and it doe block the opening for the next panel but when i am building the panel i can adjust for it and its not possible to show in cad bcz strip is not flexible in cad.

Then i added 3d models for the buck module and es32 in the pcb step and final step
![](https://fabricate.hackclub-assets.com/136c7edbc82842912b58015c146fb42fcdc7213f394b1500a2e0e03f2261e96e/image-png/image.png)
There is no cut-out for the esp32 usb c bcz its not needed and i just have to upload wled firmware once and then everything would be online and pcb case has a cut-out on the bottom left its for power in and i will directly soldre them to the pcb. IN the the step files there are jxt connect but i wont use them bcz they have  limit of 2A so thy are just as place holders and it might look like they are obstructing but in the actual build it wont matter
Lastly i made the circuit diagram for my project
![](https://fabricate.hackclub-assets.com/568f15e482bca622e84058e3c94572ef515169b5c1e593befe93d761c9a1dba7/image-png/Screenshot%202026-12-24%20124624.png)
I know its kinda hideous but that's the best i could do 😭

**Total time spent: 4h**
