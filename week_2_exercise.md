# Unix/Linux Command Week 2 Exercise

---

## 1. Describe a Unix command not discussed in class or the book (Biostar Handbook)

**Command:** `du` (Disk Usage)

**Description:**  
The `du` command estimates and displays the disk space used by files and directories. It helps monitor how much space each folder occupies.

**Use Case:**  
I would use this command to identify which directories or files are consuming the most storage space in my system, especially when cleaning up or managing limited disk resources.

**Example:**
```bash
du -sh *
```

**Explanation:**  
This shows the disk usage summary for all files and directories in the current location.

---

## 2. Describe a customization for the command you chose above (describe the effect of a flag or parameter)

**Flag:** `-h` (human-readable)

**Effect:**  
Displays file sizes in a human-readable format (e.g., KB, MB, GB) instead of bytes.

**Example:**
```bash
du -h /home/user/Documents
```

**Explanation:**  
This displays the disk usage of all items inside `/home/user/Documents` with readable units.

---

## 3. What flags make the `ls` command write out file sizes in “human-friendly” mode?

**Answer:**  
The flag is `-lh`.

- `-l` → long listing format (shows details like permissions, size, and date)  
- `-h` → human-readable sizes (e.g., 1K, 2M, 3G)

**Example:**
```bash
ls -lh
```

**Output Example:**
```
-rw-r--r--  1 user  staff   2.3K Oct 25  report.txt
drwxr-xr-x  5 user  staff   160B Oct 25  data
```

---

## 4. What flag will make the `rm` command ask for permission when removing a file?

**Answer:**  
The flag is `-i`.  
It makes `rm` interactive by prompting for confirmation before deleting each file.

**Example:**
```bash
rm -i filename.txt
```

**Output:**
```
rm: remove regular file 'filename.txt'? y
```

---

## 5. Create a nested directory structure and files

**Commands:**
```bash
mkdir -p project/data/raw project/data/processed project/scripts
touch project/data/raw/sample1.txt project/data/processed/cleaned1.txt project/scripts/analysis.sh
```

**Explanation:**  
This creates a nested directory named `project` with subfolders and files inside them.

**Resulting Structure:**
```
project/
├── data/
│   ├── raw/
│   │   └── sample1.txt
│   └── processed/
│       └── cleaned1.txt
└── scripts/
    └── analysis.sh
```

---

## 6. List the absolute and relative path to a file you have created

Assume you are in your home directory (`/home/user`).

- **Absolute Path:**  
  ```
  /home/user/project/data/raw/sample1.txt
  ```

- **Relative Path:**  
  ```
  project/data/raw/sample1.txt
  ```

---

## 7. Demonstrate path shortcuts using the home directory, current directory, and parent directory

| **Shortcut** | **Meaning**          | **Example Command** | **Description** |
|---------------|----------------------|----------------------|-----------------|
| `~`           | Home directory       | `cd ~/project`       | Moves to the “project” folder inside the home directory |
| `.`           | Current directory    | `ls .`               | Lists files in the current directory |
| `..`          | Parent directory     | `cd ..`              | Moves one level up to the parent directory |

---

*End of Exercise*

---

**Lawan Hassan Adamu**  
_Bioinformatics Foundation Course_  
**GitHub:** [https://github.com/lawanhassan](https://github.com/lawanhassan)  
**Email:** lawanhassan.ant@gmail.com / lawan.hassan@fud.edu.ng
