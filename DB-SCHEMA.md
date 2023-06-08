# DB SCHEMA
Thinking this DB will use MongoDB. I (Ryan) have not yet used this DB before. However, here is my idea in code, and I'll work on getting it in picture format a bit later.

```javascript
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  username: { type: String, required: true },
  email: { type: String, required: true },
  password: { type: String, required: true },
  // additional fields as needed
});

const User = mongoose.model('User', userSchema);

module.exports = User;
Characters Collection
javascript
Copy code
const mongoose = require('mongoose');

const characterSchema = new mongoose.Schema({
  name: { type: String, required: true },
  race: { type: String, required: true },
  items: [String],
  class: { type: String, required: true },
  level: { type: Number, required: true },
  // additional fields as needed
});

const Character = mongoose.model('Character', characterSchema);

module.exports = Character;
Posts Collection
javascript
Copy code
const mongoose = require('mongoose');

const postSchema = new mongoose.Schema({
  content: { type: String, required: true },
  userId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  // additional fields as needed
});

const Post = mongoose.model('Post', postSchema);

module.exports = Post;
Encounters Collection
javascript
Copy code
const mongoose = require('mongoose');

const encounterSchema = new mongoose.Schema({
  name: { type: String, required: true },
  description: { type: String, required: true },
  // additional fields as needed
});

const Encounter = mongoose.model('Encounter', encounterSchema);

module.exports = Encounter;
```