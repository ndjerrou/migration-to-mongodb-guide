# MongoDB Database Migration - Transfer Instructions

**Subject:** MongoDB Database Migration - Detailed Transfer Instructions

---

## Overview

Hi Saim,

We've set up a new MongoDB database and we need your help to migrate our current data. I've created a special user account for you to access the new database.

---

## Connection Information for New Database

```
Host: [YOUR_NEW_DB_HOST]
Port: [PORT_NUMBER - usually 27017]
Database: [DATABASE_NAME]
Username: saim_migration
Password: [PASSWORD_PROVIDED]
Authentication DB: admin
```

---

## Step-by-Step Migration Process

### Step 1: Backup Current Database

Create a full backup of your current MongoDB database:

```bash
mongodump --uri="mongodb://[CURRENT_USER]:[CURRENT_PASSWORD]@[CURRENT_HOST]:[PORT]/[DATABASE_NAME]" \
  --out=/backup/mongodb_backup_$(date +%Y%m%d_%H%M%S)
```

**What this does:**
- Connects to the current database with your credentials
- Creates a backup folder with timestamp
- Exports all collections in BSON format

---

### Step 2: Verify Backup

Check that the backup was created successfully:

```bash
ls -lah /backup/mongodb_backup_*/
```

You should see multiple `.bson` and `.json` files for each collection.

---

### Step 3: Restore to New Database

Restore the backup to the new database:

```bash
mongorestore --uri="mongodb://saim_migration:[PASSWORD]@[NEW_DB_HOST]:[PORT]/[DATABASE_NAME]" \
  --dir=/backup/mongodb_backup_[DATE]/ \
  --drop
```

**Important Notes:**
- Replace `[PASSWORD]` with the password provided
- Replace `[DATE]` with the actual backup folder date
- The `--drop` flag will drop existing collections before importing (use only if new DB is empty)

---

### Step 4: Verify Data Integrity

Connect to the new database and verify the data:

```bash
mongo --uri="mongodb://saim_migration:[PASSWORD]@[NEW_DB_HOST]:[PORT]/[DATABASE_NAME]"
```

In the MongoDB shell, run:

```javascript
show collections
db.collection_name.countDocuments()  // Compare with old DB
db.collection_name.findOne()         // Check sample documents
```

**Verification Checklist:**
- [ ] All collections are present
- [ ] Document counts match the old database
- [ ] Sample documents look correct
- [ ] No error messages during restore

---

### Step 5: Confirm with Me

Please provide confirmation with the following information:

✅ Number of collections migrated:  
✅ Total number of documents:  
✅ Any errors or warnings encountered:  
✅ Migration completion timestamp:  

---

## Important Notes

### ⚠️ Security

- Delete this message after completing the migration
- Don't share credentials in messages
- This user account (`saim_migration`) has limited permissions (migration only)
- Change the password immediately after migration completion

### ⚠️ Downtime Management

- We recommend doing this during off-peak hours
- Application will need to be stopped during the final restore step
- Expected downtime: [TIME ESTIMATE]

### ⚠️ Rollback Plan

- Keep the old database running for 48 hours after migration
- If anything goes wrong, we can revert to the old database
- Don't delete old backups until we confirm everything is working

---

## Timeline

- **Expected start:** [DATE/TIME]
- **Expected duration:** [DURATION]
- **Deadline:** [DATE]
- **Confirmation needed by:** [DATE]

---

## Troubleshooting

### Common Issues

**Issue: Authentication Failed**
```bash
# Try with explicit authentication database
mongodump --authenticationDatabase admin --uri="mongodb://..."
```

**Issue: Connection Timeout**
- Check if firewall is blocking the connection
- Verify host and port are correct
- Check if database is accessible from your location

**Issue: Permission Denied**
- Verify the `saim_migration` user has the correct permissions
- Contact the database administrator

---

## Next Steps

Please confirm receipt of this message and let us know:

1. ✅ When you can start the migration
2. ✅ If you need any clarifications on these steps
3. ✅ Your estimated completion time

We're available for any questions during the process.

Thank you for your support in this transition!

**Best regards,**  
[YOUR_NAME]

---

## Reference Information

**Old Database Details:**
- Host: [CURRENT_HOST]
- Port: [CURRENT_PORT]
- Database: [DATABASE_NAME]

**New Database Details:**
- Host: [NEW_DB_HOST]
- Port: [NEW_DB_PORT]
- Database: [DATABASE_NAME]
- Migration User: `saim_migration`

---

*Last Updated: 2025-10-25*  
*Status: Pending Migration*
