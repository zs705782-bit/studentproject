# studentproject

Simple Docker task that copies `student.txt` into `/app` and prints its contents.

## Build & Run
```bash
docker build -t student-task .
docker run --rm student-task
