The basic explanation of the model is this:

You just have to hold onto the display letter in front of the camera without moving too much ( even if you gotta pee, HOLD IT IN!) 
and the letter recognition may happen and may not happen, nature's way of rare occurences.
(The reason I am pushing this model out even though it is cranky is because I'm sick of people thinking that everything must have a perfect result,
flash news I'm human, I'm imperfect and I'm opposed to blanketing that fact,
so enjoy my imperfect first trial model, I'll either make an improved version of this or send in the second model)

This is the work flow:
┌─────────────────────────────┐
│       main.py               │
│          ↓                  │
│    Load trained model       │
│          ↓                  │
│      Open webcam            │
│          ↓                  │
│      Read frame             │
│          ↓                  │
│     Is there a character?   │
│       ↙       ↘            │
│     NO         YES          │
│     ↓           ↓           │
│  do nothing   preprocess    │
│                 ↓           │
│              predict        │
│                 ↓           │
│             display "A"     │
└─────────────────────────────┘
