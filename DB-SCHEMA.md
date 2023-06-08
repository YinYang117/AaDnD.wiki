# DB SCHEMA
Thinking this DB will use MongoDB. I (Ryan) have not yet used this DB before. However, here is my idea in code, and I'll work on getting it in picture format a bit later.

```javascript
const mongoose = require('mongoose');

// Users:

const userSchema = new mongoose.Schema({
  username: { type: String, required: true },
  email: { type: String, required: true },
  password: { type: String, required: true },
  usertype: { type: Number, required: true },
});

const User = mongoose.model('User', userSchema);

// Characters:

const characterSchema = new mongoose.Schema({
  name: { type: String, required: true },
  appearance: { type: String, required: true }, // or description
  race: { type: String, required: true },
  // add fields for common modifiers that are applied through race, backgrounds, etc. 
  // Such as vision, tool proficiencies, non-game-mechanic traits, flavortext choices, etc.
  background: { type: String, required: true },
  height: { type: String, required: false },
  weight: { type: String, required: false },
  age: { type: String, required: false },
  speed: { type: String, required: true },
  sizeCategory: { type: String, required: true }, // or \/
  // ^ type: Number. Starting from 0: [tiny, small, medium, large, huge, gargantuan, colosal]
  class: { type: String, required: true },
  level: { type: Number, required: true },
  items: [String],
  spellsKnown: [String],
  hitdice: { type: Number, required: true },
  hitpointMax: { type: Number, required: true },
  hitpointCurrent: { type: Number, required: true },
  hitpointTemporary: { type: Number, required: true },
  deathSaves: { type: Number, required: true },
  mainHand: { type: String, required: true },
  offHand: { type: String, required: true },
  // clothes: { type: String, required: true }, // Maybe...


});

const Character = mongoose.model('Character', characterSchema);

// Posts:

const postSchema = new mongoose.Schema({
  content: { type: String, required: true },
  image: { type: ?, required: false } // Not sure type
  userId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true }, // or ownerId
  edited: { type: Boolean, default: false }
  editTimestamp: { type: String, required: false },
});

const Post = mongoose.model('Post', postSchema);

// Encounters

const encounterSchema = new mongoose.Schema({
  name: { type: String, required: true },
  description: { type: String, required: true },
  combatants: [String],
  expRewards: { type: Number, required: true },
  hasResolved: { type: Boolean, default: false }
  turnOrder: [String],
  // additional fields as needed
});

const Encounter = mongoose.model('Encounter', encounterSchema);
```