## Current

I'm trying react-dropzone. It does not give you the full path to selected file(s), so I'm wondering how to actually import a file when you don't know its location.

---

1. Data already in db is never chnaged ??
2. New data is appended to existing data.
3. `dataFilename` is no longer useful ??
   - Or could it be seed data
   - No, I mean for me yes for User-A no
     - User-A will not have a 'data' folder to put files into bec code will come from browser.

So,

- `dataFilename` is removed from `db.accounts`.
- User clicks 'import' and selects one or more files.
- User selects account for each file.
- User clicks 'import' and the new data is imported.

But, what about dev? That will be tedious.

- In dev can read seed files from data/.
