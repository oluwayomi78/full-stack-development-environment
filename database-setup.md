
---

### 5️⃣ **database-setup.md**

```markdown
# Database Setup

You can use MongoDB, MySQL, or PostgreSQL. MongoDB is recommended for Node.js beginners.

## MongoDB Local Installation (Ubuntu)

```bash
sudo apt install mongodb
sudo systemctl start mongodb
sudo systemctl status mongodb

MongoDB Atlas (Cloud)

Go to https://mongodb.com
 and create a free cluster.

Get the connection string.

Use Mongoose to connect your Node.js app to the database.

const mongoose = require('mongoose');
mongoose.connect('your_connection_string', { useNewUrlParser: true, useUnifiedTopology: true });