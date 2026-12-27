# Hospital management in C

A terminal program that manages the patients of a hospital with five departments. I built it at ESI to practise data structures without any library.

## Features

* Add, delete, display and search for patients. Search uses the social security number.
* Patients with a higher priority go first.
* Five departments: cardiology, surgery, orthopedics, internal medicine and ENT.

## Data structures

```
linked list of departments
  └── each department has a queue of patients, ordered by priority
```

## Run it

The program uses `windows.h`, so it needs Windows and a C compiler such as GCC.

```bash
gcc main.c -o hospital
./hospital
```

The full report is in [Report_TP1_G02.pdf](Report_TP1_G02.pdf).
