Setting up on-playa is a long process, but getting the order right will speed things up, and help plan for the amount of humanpower you'll need for each step.

## Setup Dome

The dome is made of very sturdy and heavy 1.5 inch steel conduit. It should require the combined effort of about 30+ people, or a crane.

**Build the dome top-down**. This is ideal for many reasons, but possibly the best reason is it's easier to start the top with a few people, and collect more people later on. Do not attempt bottom-up, it is likely impossible.

Have two teams, consisting of the following people:

* 1 person with an impact driver
* 1 person with a wrench
* 3-4 people to hold the freely dangling edges of the dome. **THEY NEED WORK GLOVES**

Each node will need: 1 bolt, 2 washers, 5-6 edge struts, then 2 washers, a lock washer, and a nut. Due to variation in how each conduit was pressed, in order to get the nut to fit you might have to hold the edges in a strange orientation. Then use the impact driver to get the nut onto the bolt, and fix it from there.

## Setup Wiring Harnesses

Once the dome is complete, let everyone know that the next phase will just take half a dozen people who like climbing. Zip-tie the control boxes to their appropriate positions, then run the cabling along the edges of the dome. This might change, but the layout in 2017 and 2018 was the following layout, which we have covers that form nice hexigons for shade during the day: https://drive.google.com/drive/u/0/folders/0B1UWAEcJUW85NXNXb2R5TGRENmM

While doing this, make sure none of the wire nuts have fallen off. That could be cat-astrophic.

It would be best to attach wiring harnesses with reusable velcro straps. In the past we've used zip-ties. Try to save your longer zip-ties for the triangles; you will need a lot.

## Test Triangles

We probably lost some triangles. While those are being wired up, someone can go through all of the bins and test to see if they work. You can use something like [this controller](https://www.amazon.com/BTF-Lighting-Wireless-Bluetooth-Controller-SP105E/dp/B06XXCC17Y/ref=sr_1_2?ie=UTF8&qid=1536359272&sr=8-2&keywords=apa102+controller&tag=02-x-20) to do so. When testing, test a bunch at a time until you are positive you have a triangle with a good input; then use that triangle to test the output of other triangles in question.

The main thing to look out for here are triangles with bad output (this is fine), and those that don't work at all. Mark the bad output ones with tape, and in the next step instruct people that they should go at the end of harnesses (the nodes with smaller wire nuts).

## Wire up Triangles

Use [12-inch zip ties](https://www.amazon.com/Tensile-Strength-Flurhrt-Outdoor-Resistant/dp/B06XD17W7W/ref=pd_sim_60_2?_encoding=UTF8&pd_rd_i=B06XD17W7W&pd_rd_r=d7c7f82c-b2ed-11e8-a3d9-8f6065affc51&pd_rd_w=Pn2TM&pd_rd_wg=8kK6W&pf_rd_i=desktop-dp-sims&pf_rd_m=ATVPDKIKX0DER&pf_rd_p=18bb0b78-4200-49b9-ac91-f141d61a1780&pf_rd_r=B53J76AD3QK0HGH8ZT5P&pf_rd_s=desktop-dp-sims&pf_rd_t=40701&psc=1&refRID=B53J76AD3QK0HGH8ZT5P&dpID=51pm3m8pl6L&preST=_SY300_QL70_&dpSrc=detail&tag=02-x-20) for this, and make sure they aren't hella thick, so they go through the pre-drilled corners of each acrylic triangle.

## Power the dome

We found that each power box needs its own line to the spider-box/generator, otherwise it will blow the GFCI fuse. Once these are wired up and you turn on the dome, you should see everything be blue. This is good, it means the Pixelpushers powered up and told all of their LED chains to be their default blue.

## Flip triangles in software

Approximately 50% of the triangles will have probably been reversed in their chirality. This is fine, and can/should be fixed in software by reversing the order of the nodes.