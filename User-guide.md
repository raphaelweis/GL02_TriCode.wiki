# GL02_TriCode

Welcome to the GL02_TriCode user guide!

## Installation and requirement

- Recent LTS version of Node.js
- npm package management tool 

Before using this software, you must install all dependencies using the following command: 

```bash
npm install
```

You can then access the software documentation with:
```bash
node ./caporalCli.js --help
```

## Software use

You can execute this software in command line. Here are all the useful commands that you could need and how to use them.

### EF0

**For a given course, gets all the associated classrooms and for which course type it is used (lecture, tutorial, lab work)**

This command requires 2 arguments : a file path to search in, and a course id to search for.

```bash
node ./caporalCli.js get-classroom ./sample.cru +AP03
```

### EF1

**For a given classroom, gets its capacity**

This command requires 2 arguments : a file path to search in, and a classroom id to search for.

```bash
node ./caporalCli.js get-capacity ./sample.cru B103
```

### EF2

**For a given classroom, gets all available timeslots**

This command requires 1 arguments : a classroom id to search for in all CRU files.

```bash
node ./caporalCli.js get-slots B101
```

### EF3

**For a given timeslot, gets all available classrooms for this week**

This command requires 2 arguments : a file path to search in, and a timeslot given as `DAY HH:MM`.

```bash
node ./caporalCli.js get-free-classrooms sample.cru J 12:00
```

### EF4

**For given period, creates a ICS file to be used as a timetable**

This command requires at least 3 arguments : A start date as YYYY-MM-DD, an end date as YYYY-MM-DD, and between 1 and 6 course id.

You can also provide a valid file path to create the file in. The file will be created in the current directory if no file path is provided.
 
```bash
node ./caporalCli.js get-calendar 2024-12-06 2024-12-20 +NF16 +GL02 +PO03
```

### EF5
**For a given file, displays a list of calssrooms ranked by occupancy and generates a visualization of the classrooms occupancy rate** 

This command requires 1 arguments : a file path to get classrooms from.

```bash
node ./caporalCli.js generate-occupancy sample.cru
```

### EF6

**For a given file, displays a list of classrooms ranked by capacity and generates a visualization of the classrooms capacity** 

This command requires 1 arguments : a file path to get classrooms from.

```bash
node ./caporalCli.js rank-classrooms sample.cru
```