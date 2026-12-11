# Linux-IPC-Shared-memory
Ex06-Linux IPC-Shared-memory

# AIM:
To Write a C program that illustrates two processes communicating using shared memory.

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - Shared Memory

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## Write a C program that illustrates two processes communicating using shared memory.
```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <sys/wait.h>

#define SHM_SIZE 1024

int main() {
    key_t key = 1234;

    // Step 1: Create a shared memory segment
    int shmid = shmget(key, SHM_SIZE, IPC_CREAT | 0666);
    if (shmid < 0) {
        perror("shmget failed");
        exit(1);
    }

    pid_t pid = fork();

    if (pid < 0) {
        perror("fork failed");
        exit(1);
    } 
    else if (pid == 0) {
        // Child Process: Reader
        sleep(1); // Wait for parent to write data

        char *shared_mem = (char *)shmat(shmid, NULL, 0);
        if (shared_mem == (char *)-1) {
            perror("shmat failed in child");
            exit(1);
        }

        printf("Child Process (PID %d): Read from shared memory -> \"%s\"\n",
               getpid(), shared_mem);

        // Detach shared memory
        shmdt(shared_mem);
        exit(0);
    } 
    else {
        // Parent Process: Writer
        char *shared_mem = (char *)shmat(shmid, NULL, 0);
        if (shared_mem == (char *)-1) {
            perror("shmat failed in parent");
            exit(1);
        }

        const char *message = "Hello from Parent Process via Shared Memory!";
        strcpy(shared_mem, message);
        printf("Parent Process (PID %d): Wrote to shared memory -> \"%s\"\n",
               getpid(), shared_mem);

        // Detach shared memory
        shmdt(shared_mem);

        // Wait for child process to finish reading
        wait(NULL);

        // Remove the shared memory segment from the kernel
        shmctl(shmid, IPC_RMID, NULL);
        printf("Parent Process: Shared memory segment removed.\n");
    }

    return 0;
}
```
## OUTPUT
<img width="364" height="66" alt="image" src="https://github.com/user-attachments/assets/1a5a9ce5-b99f-43b0-8d38-e73b21d76bb6" />

<img width="780" height="150" alt="image" src="https://github.com/user-attachments/assets/7bbd1c35-e6bc-4322-ab6e-7fecd4730b03" />

# RESULT:
The program is executed successfully.
