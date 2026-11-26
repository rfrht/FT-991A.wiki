# Grounding issues in Tuner Unit causes high SWR warning after tuning

After using your Internal Tuner to tune in 7 MHz and lower bands (also happening in 20 and 15m to as per [report](https://groups.io/g/FT-991A/topic/tuner_unit_grounding_issues/74105294?p=,,,20,0,0,0::recentpostdate%2Fsticky,,,20,2,0,74105294)), the radio may tune it - but when you transmit, you are presented the `HI-SWR` warning - with VSWR tending to infinite.

This happens because the FT-991/A (and potentially the non-A models) has a grounding issue in the Tuner Unit.

I have seen [floating over the internet](https://www.facebook.com/groups/495677860608296?view=permalink&id=1603773019798769&refid=18&_ft_=qid.6824873400990788261%3Amf_story_key.1603773019798769%3Agroup_id.495677860608296%3Atop_level_post_id.1603773019798769%3Atl_objid.1603773019798769%3Acontent_owner_id_new.785333742%3Asrc.22%3Aphoto_attachments_list.[10157661256203743%2C10157661256683743%2C10157661256813743%2C10157661260323743%2C10157661262113743]%3Astory_location.6%3Astory_attachment_style.album%3Afilter.GroupStoriesByActivityEntQuery&__tn__=*W-R) a few articles mentioning this issue - this is because the ground solder contact points at the bottom of the tuner unit are bathed with varnish/lacquer.

Initially I was skeptical of it - this looked like something too stupid and hey, mine is a 2018 FT-991A! - until I the day I needed to do a test in 7.290, a tad higher in 40m band and with higher VSWR and used the radio tuner. As soon I hit the PTT the `HI SWR` started flashing - and I went to investigate.

To my shock, it was indeed the case - at the bottom side of the board, the "soldered" contacts that are supposed to provide a better contact with the radio chassis, are all **covered by some kind of varnish/lacquer**!

![ft-991a-tuner-unit-bad-grounding-1](https://user-images.githubusercontent.com/3044503/81485533-1c548300-9224-11ea-9e50-88a2408256ec.jpg)

*Continuity test 1 - No continuity*

![ft-991a-tuner-unit-bad-grounding-2](https://user-images.githubusercontent.com/3044503/81485532-1b235600-9224-11ea-9d84-643e2d2206df.jpg)

*Continuity test 2 - Trying other contacts. No continuity too.*

# Fixing it

Estimated time: **30-45 minutes**.

Removing the Tuner Unit is pretty straightforward.

1. Remove the side strap
2. Remove the bottom cover
3. The Tuner Unit is covered by a metal cover. Remove the four screws holding the metal cover and open it. Disregard the RTL-SDR in the picture, heh.

![ft-991a-tuner-unit-2](https://user-images.githubusercontent.com/3044503/81561693-f46f3780-9369-11ea-9d32-1d74e4e97ad0.jpg)

*Tuner Unit screws*

4. Carefully remove the control cable (orange arrow). Remember the lid holding it (violet star, upper left side)
5. Carefully remove the two coax cables (blue arrows)
6. Remove the screws that attaches the tuner unit (red arrows)

![ft-991a-tuner-unit-3](https://user-images.githubusercontent.com/3044503/81485912-6854f700-9227-11ea-821f-ebfa7e64a5a6.jpg)

*Tuner unit removal. Image credits: Waruna Illukpitiya, 4S6WLX*

7. **Extra Carefully** remove the tuner unit by tilting it - there are thermal pads between the board and the chassis - and they stick. Move the board to unstuck it and remove from the radio.
8. **Notice** the position of the three thermal pads - they are exactly under the three relay banks.

After removing, check the board's flip side:

![ft-991a-tuner-unit](https://user-images.githubusercontent.com/3044503/81485534-1ced1980-9224-11ea-944c-8556358a9161.jpg)

*FT-991A Tuner Unit - Bottom side. Arrow points the ground connections to the chassis*

Do the continuity tests on *all four* ground connections. If yours has no varnish/lacquer in any of them, reassemble your equipment. Probably someone else fixed it. Otherwise... Keep reading.

This lacquer is *hard* to remove - I did not have isopropyl alcohol, don't know if is it effective to dilute it - So I removed it using a sharp and delicate knife, and gently removing the lacquer from the contacts, on all four contact points.

After you got **good connectivity** on **all four screw contacts**, clean the area with alcohol, remove any residue and reposition the thermal pads *under the relay bank*.

![ft-991a-tuner-unit-fixed-grounding-1](https://user-images.githubusercontent.com/3044503/81485536-1d85b000-9224-11ea-9d41-f231711b896d.jpg)

*Continuity test - test 1*

![ft-991a-tuner-unit-fixed-grounding-2](https://user-images.githubusercontent.com/3044503/81485537-1d85b000-9224-11ea-8df5-25e58a1ff8fb.jpg)

*Continuity test - test 2*

Take the opportunity to clear with alcohol the chassis' contact points where you will screw the Tuner Unit.

Reassemble the tuner unit: don't forget to reconnect the Control Cable, the Lid and the two coaxial cables. Ensure to give a good (not excessive) torque on the screws.

Close the equipment and that's it. 

## More possible culprits
Ivo [LZ7ST](https://www.qrz.com/db/LZ7ST) also found that his transceiver covers were coated with a fine layer of black paint (the finishing of the radio) near the grounding points, that also contributed to the issue. [Check his post in FT-991A Groups.io mailing list](https://groups.io/g/FT-991A/message/4689).

# Why did this cause the failure?

- But what about the screw? It has a copper ground pad in the board upper side that makes contact with the screw and it is attached to the chassis - that should be enough to conduct the energy right?

Well - technically yes. The board is grounded to the chassis: However, it uses two different contacts: The board makes contact with the screw, and the screw with the chassis. And this is good enough for DC power. But remember, we are talking about Radio Frequency grounding. Keep reading.

Now a thinking exercise: Let a RF signal that comes from the **bottom side** of the board and needs to go to the ground: It comes from the component lead, enters the board track - and the track does not make any direct contact to the chassis - so the signal have to emerge to the upper side of the board through a (very small) via, enter the upper side board track, flow to the screw - which finally gets contact with the chassis and is drained. While with a clear ground contact, the aforementioned signal would just flow to the nearest ground pad and make **direct** contact with the aluminum chassis.

Far from optimal.

# FT-DX101D / FT-DX101MP

To my absolute surprise and astonishment, the brand new FT-DX101D / FT-DX101MP are **also affected** by this same issue.

Yvo Muniz from [Alpha Telecom](https://www.youtube.com/user/PY2YVO/videos?view=0&sort=dd&flow=grid) was [repairing an FT-DX101D that had an PCB holed out due to electrical discharge](https://www.youtube.com/watch?v=YJQVgJkTf-w). In 101D, it happens that the RF connectors goes out in the Tuner Unit board. So in order to repair the board he went to examine against the existence of varnish/lacquer in ground pads.

Well - it was true. See the pictures for yourself.

![FT-DX101D Tuner Unit - Poor grounding in Tuner Unit - Ground pads covered by varnish/lacquer](https://user-images.githubusercontent.com/3044503/83423910-050f4c80-a402-11ea-8661-015c986c0b4f.jpeg)

*FT-DX101D Tuner Unit - Poor grounding in Tuner Unit - Ground pads covered by varnish/lacquer.*

*Image: Yvo Muniz, [Alpha Telecom](https://www.youtube.com/user/PY2YVO/videos?view=0&sort=dd&flow=grid)*

![FT-DX101D Tuner Unit - Poor grounding in Tuner Unit - Removing lacquer from ground pads](https://user-images.githubusercontent.com/3044503/83423444-5d921a00-a401-11ea-9861-a7e9828f49ad.jpeg)

*FT-DX101D Tuner Unit - Poor grounding in Tuner Unit - Removing varnish/lacquer from grounding pads.*

*Image: Yvo Muniz, [Alpha Telecom](https://www.youtube.com/user/PY2YVO/videos?view=0&sort=dd&flow=grid)*

So I would strongly recommend checking your brand new equipment, as well your 991/991A too - seems to be a standard manufacturing practice.

Hope that helps; 73 de PY2RAF.

![](https://rf3.org:8443/q/wink-ground.png)

## [Back to Home](https://github.com/rfrht/FT-991A)