Today's Learning:

**Date:** 02-Dec-2026

## Topics Covered

### 1. Linux Navigation & System Information
Learned how to identify the current user, navigate the filesystem, and inspect directory contents.

**Commands Practiced**
```bash
whoami
pwd
ls
ls -l
```

**Key Learnings**
- Identified the currently logged-in user.
- Displayed the current working directory.
- Listed files and directories with detailed information.

---

### 2. File and Directory Management
Created and managed directory structures, moved files between directories, and renamed files.

**Commands Practiced**
```bash
mkdir project
mkdir -p project/{docs,scripts}
mv docs/report.txt scripts/weekly_report.txt
touch report.txt
touch notes.txt
touch config.txt
rm test.txt
```

**Key Learnings**
- Created nested directory structures.
- Moved and renamed files using a single command.
- Created empty files for testing and practice.
- Removed unnecessary files safely.

---

### 3. File Content Management
Created files, viewed file content, and appended data to existing files.

**Commands Practiced**
```bash
cat weekly_report.txt
echo "Linux basics" > weekly_report.txt
echo "Permissions" >> weekly_report.txt
echo "Users and Groups" >> weekly_report.txt
echo "Shell scripting" >> weekly_report.txt
```

**Key Learnings**
- Understood the difference between overwrite (`>`) and append (`>>`).
- Viewed file contents using `cat`.
- Practiced creating structured text files.

---

### 4. Text Searching and Processing
Searched file content and analyzed text using Linux utilities.

**Commands Practiced**
```bash
grep "Linux" weekly_report.txt
grep "Users" weekly_report.txt
grep -i "linux" weekly_report.txt
grep -c "apple" data.txt
grep "ERROR" app.log

wc weekly_report.txt
wc -l weekly_report.txt
wc -w weekly_report.txt
wc -c weekly_report.txt
```

**Key Learnings**
- Used `grep` to search for patterns in files.
- Counted occurrences of specific text.
- Calculated line, word, and character counts using `wc`.

---

### 5. User and Group Administration
Performed basic Linux user and group management operations.

**Commands Practiced**
```bash
sudo useradd alice
id alice

sudo groupadd developers

sudo usermod -aG developers alice

groups alice
```

**Key Learnings**
- Created users and groups.
- Added users to supplementary groups.
- Verified user and group information using `id` and `groups`.

---

### 6. File Ownership Management
Modified file ownership and group assignments.

**Commands Practiced**
```bash
sudo chown alice report.txt
sudo chown alice:developers report.txt
```

**Key Learnings**
- Changed file owners.
- Assigned files to specific groups.
- Verified ownership changes using `ls -l`.

---

### 7. Linux Permissions
Learned and practiced Linux permission management.

**Commands Practiced**
```bash
chmod +x backup.sh
chmod 750 report.txt
ls -l backup.sh
```

**Key Learnings**
- Understood read (`r`), write (`w`), and execute (`x`) permissions.
- Made shell scripts executable.
- Interpreted symbolic and numeric permissions.
- Learned permission mapping such as `rwxr-x--- = 750`.

---

### 8. File Search and Wildcards
Practiced locating files and filtering results using wildcards.

**Commands Practiced**
```bash
find . -name "config.txt"

ls *.txt
ls *.sh
ls test*
ls test?.txt
```

**Key Learnings**
- Located files using `find`.
- Used `*` and `?` wildcards for pattern matching.
- Filtered files based on naming conventions.

---

## Overall Outcome

Successfully completed hands-on practice covering:

- Linux navigation and system information
- File and directory management
- File content creation and modification
- Text searching and processing with `grep` and `wc`
- User and group administration
- File ownership management
- Linux permissions and execution rights
- File searching and wildcard pattern matching
