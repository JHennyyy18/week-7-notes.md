Wk 7

Lecture: 

TETRARCHs (Transforming Data Reuse in Archaeology)
The project spans multiple European countries
Improving reuse of archaeological data
Using storytelling to make data more accessible and meaningful
Promoting equity, justice, and democracy in archaeological knowledge-sharing
Part of an ongoing seminar series about digital heritage, collaboration, and narrative approaches


Digital Archaeology
Definition
The intersection of archaeology, computer science, and history , using data-driven methods to explore human culture
Purpose
Not to replace traditional archaeology, but to enhance interpretation and expand analytical possibilities

Many archaeologists are skeptical of data-driven work
Preference for traditional interpretive writing over modeling or simulation
Lack of data literacy remains a barrier within the discipline


Possibililities
Digital tools enable new ways to “see” the past
Open data and transparency can democratize archaeological knowledge
Simulations can test “what-if” scenarios, eg, how societies respond to crisis, trade, or environmental change

Storytelling 
Storytelling isn’t just communication , it’s a method of analysis and engagement
Digital storytelling can:
Make data more relatable and emotionally resonant
Connect academic work to public audiences
Highlight ethical and social dimensions of archaeology (eg, who owns the past?)


Accessibility
Open data sharing
Essential for collaboration and transparency
Reusability
researchers should build systems that allow others to test or expand on their data
Collaboration between historians, programmers, artists, and archaeologists
The goal is to make archaeology more participatory


Technology 
Warns against overreliance on computation 
numbers don’t tell the whole story
Advocates for “enchantment” in digital archaeology:
Technology should inspire wonder and curiosity about the past
Digital methods are tools for storytelling, not just data processing
Highlights ethical responsibility in data reuse , respecting cultural heritage and digital preservation




Readings:
1 Sara Perry – “The Enchantment of the Archaeological Record” 
Enchantment 
Not fantasy, but an emotional and ethical re-engagement with the material world
Encourages awareness, care, and public connection
How to Re-Enchant Archaeology:
Use storytelling, aesthetics, and sensory experience


Bring in digital and interactive tools


Prioritize collaboration, curiosity, and care over efficiency


Examples:
Public archaeology
Heritage art projects
Emotional and creative engagement with the past
2 Walsh, Graham, Gorman, Brousseau, & Abdullah – “Archaeology in Space: The SQuARE Project on the ISS” 
Main Idea:
First archaeological experiment in space 
studying how humans interact with material culture in microgravity
How:
Astronauts set up six 1x1 ft “sampling squares” in everyday ISS areas


Photos taken daily for 60 days
 focus here on Squares 03 & 05 (communal spaces)


Findings:
Objects behave differently (floating, clustering, sticking)


Astronauts adapt creatively
repurposing and reorganizing tools and objects


Even in high-tech space, humans still create order, memory, and a sense of “home”


Space is a cultural landscape, not just scientific


Shows how humans build social meaning anywhere


3 Jeremy Huggett – “Is Less More? Slow Data and Datafication in Archaeology” 
Main Idea:
Critiques archaeology’s obsession with “big data”  Argues for “slow data” focusing on reflection, context, and ethics over speed and volume
Problems with Big Data:
Too much data, too little interpretation


Loss of context and purpose


Field risks being driven by tech rather than questions


Slow Data Approach:
Inspired by “slow food” / “slow science”


Encourages thoughtful, ethical data practices


Focus on provenance, purpose, and politics of data



Journal: 

“The enchantment of the digital lies not in its perfection, but in its ability to make us see our world differently.” , Perry, *The Enchantment of the Archaeological Record* (2019, p. 368).

This quote really stuck with me because it summed up what this week felt like , frustrating, surprising, and kind of magical all at once. Working with neural networks to classify Roman pottery didn’t feel like the kind of archaeology I imagined doing, but the more I got into it, the more I saw what Perry meant about “enchantment.” There was a strange sense of wonder watching a machine start to recognize patterns in ancient objects. It reminded me that digital archaeology isn’t just about efficiency , it’s about finding new ways to connect with the past.

Getting the TensorFlow image classifier running was not smooth. I spent more time than I’d like to admit just getting the dataset to unzip properly. But once I finally saw the folders of Roman ware types appear, it felt real , like I was actually doing archaeology, just with different tools. Using a pre-trained MobileNetV2 model helped me understand how “transfer learning” works, and when I watched the model improve over each epoch, I couldn’t help but feel proud. It was a small success, but it made me think of digital archaeology as something creative, not just technical.

Of course, it wasn’t perfect. When I tested the model with a new image, it misclassified it completely. At first I was annoyed, but then I thought about Huggett’s argument for “slow data.” He says archaeology needs to move away from the obsession with big data and speed, and instead take time to reflect on meaning and context. That hit home. The model’s failure made me slow down and think about what the data actually represented , who chose it, what was missing, and how those choices shaped the “knowledge” the machine was building.

That also led me to some ethical questions. Neural networks rely on massive datasets, but who’s behind those datasets? Who labels all those images? There’s invisible human labour in every “automated” system. It made me realize that even though these tools seem efficient, they’re built on layers of unseen work , often by people who aren’t credited or fairly paid. Perry’s call for care and collaboration feels especially relevant here: digital archaeology shouldn’t just reuse data, it should respect it , and the people behind it.

I kept thinking, too, about the SQuARE project that Walsh and others wrote about , the archaeology of the International Space Station. It showed that even in a high-tech environment, people still create meaning through objects and routines. That connection between people and material culture exists everywhere, even in code. My little neural network felt like a micro-version of that: trying to trace human behavior through patterns of data.

Looking back, I can see both the technical and emotional sides of this experience. The successes , getting the model to train, seeing it recognize pottery , were definitely rewarding. But the “friction” moments, like debugging errors or realizing how dependent I was on existing data, were what really made me think critically. In the end, I think Perry’s “enchantment” is the right word. Neural networks aren’t just about machine learning , they’re about us learning too, and finding new ways to stay curious about the past.
