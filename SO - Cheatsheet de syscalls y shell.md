---
categories:
  - "[[ITBA.base|ITBA]]"
Tags:
  - cheatsheet
Materia: "[[SO.base|SO]]"
temas:
  - Cheatsheet
  - Syscalls POSIX
  - fork, exec y waitpid
  - File descriptors
  - Pipes
  - Memoria compartida
  - Semáforos
  - pthreads
  - Comandos de shell
---
# SO - Cheatsheet de syscalls y shell

[SO](Categories/SO.base)

Las llamadas POSIX de la materia con un ejemplo de cada patrón. Todas devuelven `-1` si fallan (las de `pthread` devuelven el código de error), y `perror("nombre")` muestra el motivo.

## Qué quiero hacer

| Quiero… | Uso | Teoría |
|---|---|---|
| Crear un proceso y correr otro programa | `fork` + `execvp` + `waitpid` | [Procesos](Procesos.md) |
| Conectar dos procesos | `pipe` + `dup2` | [PIPELINES](PIPELINES.md) |
| Compartir datos sin copiarlos | `shm_open` + `mmap` | [IPC](IPC.md) |
| Evitar una race condition | semáforo o mutex | [IPC](IPC.md) |
| Varios hilos en un proceso | `pthread_create` + `pthread_join` | [Threads](Threads.md) |

## Procesos

| Llamada | Qué hace |
|---|---|
| `pid_t fork(void)` | duplica el proceso: devuelve 0 en el hijo y el PID del hijo en el padre |
| `int execvp(file, argv)` | reemplaza el programa; si vuelve, falló. `argv` termina en `NULL` |
| `pid_t waitpid(pid, &status, opts)` | espera a un hijo; `-1` es cualquiera, `WNOHANG` no bloquea |
| `void exit(status)` | termina el proceso |
| `getpid()`, `getppid()` | PID propio y del padre |
| `int kill(pid, sig)` | manda una señal |

```c
#include <stdio.h>
#include <stdlib.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return 1; }
    if (pid == 0) {                       // hijo
        char *argv[] = {"echo", "hola", NULL};
        execvp(argv[0], argv);
        perror("execvp");                 // sólo si exec falló
        exit(1);
    }
    int status;                           // padre
    waitpid(pid, &status, 0);
    if (WIFEXITED(status))
        printf("termino con %d\n", WEXITSTATUS(status));
    return 0;
}
```

Si el padre no hace `wait`, el hijo terminado queda **zombie**. Si el padre muere antes, al hijo lo adopta `init`.

## Archivos y file descriptors

| Llamada | Qué hace |
|---|---|
| `int open(path, flags, mode)` | devuelve un fd. Flags: `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREAT`, `O_TRUNC`, `O_APPEND` |
| `ssize_t read(fd, buf, n)` | bytes leídos; **0 es fin de archivo** |
| `ssize_t write(fd, buf, n)` | bytes escritos, pueden ser menos que `n` |
| `off_t lseek(fd, off, whence)` | mueve la posición |
| `int dup2(viejo, nuevo)` | hace que `nuevo` apunte a lo mismo que `viejo` |
| `int close(fd)` | cierra |
| `int stat(path, &st)` | tamaño, permisos e i-node |

Los fds 0, 1 y 2 son entrada, salida y error. Se heredan con `fork` y sobreviven a `exec`.

## Pipes

Equivale a `echo hola | tr a-z A-Z`:

```c
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    int p[2];                             // p[0] lee, p[1] escribe
    if (pipe(p) == -1) return 1;

    if (fork() == 0) {                    // escritor
        dup2(p[1], STDOUT_FILENO);
        close(p[0]); close(p[1]);
        execlp("echo", "echo", "hola", (char *)NULL);
        _exit(1);
    }
    if (fork() == 0) {                    // lector
        dup2(p[0], STDIN_FILENO);
        close(p[0]); close(p[1]);
        execlp("tr", "tr", "a-z", "A-Z", (char *)NULL);
        _exit(1);
    }
    close(p[0]); close(p[1]);             // si no, el lector nunca ve EOF
    while (wait(NULL) > 0);
    return 0;
}
```

Para procesos sin parentesco: `mkfifo(path, 0600)` y después `open`.

## Memoria compartida y semáforos

| Llamada | Qué hace |
|---|---|
| `shm_open(name, flags, mode)` | crea o abre el objeto; el nombre empieza con `/` |
| `ftruncate(fd, size)` | le da tamaño |
| `mmap(NULL, size, PROT_READ\|PROT_WRITE, MAP_SHARED, fd, 0)` | lo mapea en el proceso |
| `munmap`, `shm_unlink` | lo desmapea; borra el nombre |
| `sem_open(name, O_CREAT, mode, valor)` | crea o abre un semáforo con nombre |
| `sem_wait`, `sem_post` | `down` y `up` |
| `sem_close`, `sem_unlink` | lo cierra; borra el nombre |

```c
#include <fcntl.h>
#include <semaphore.h>
#include <stdio.h>
#include <sys/mman.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    int fd = shm_open("/demo_shm", O_CREAT | O_RDWR, 0600);
    if (fd == -1 || ftruncate(fd, sizeof(int)) == -1) { perror("shm"); return 1; }
    int *n = mmap(NULL, sizeof(int), PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
    sem_t *mutex = sem_open("/demo_sem", O_CREAT, 0600, 1);
    if (n == MAP_FAILED || mutex == SEM_FAILED) { perror("init"); return 1; }

    *n = 0;
    pid_t pid = fork();
    for (int i = 0; i < 1000; i++) {      // padre e hijo
        sem_wait(mutex);
        (*n)++;                           // región crítica
        sem_post(mutex);
    }
    if (pid == 0) _exit(0);
    wait(NULL);
    printf("%d\n", *n);                   // 2000
    shm_unlink("/demo_shm");
    sem_unlink("/demo_sem");
    return 0;
}
```

**Productor-consumidor** con buffer de tamaño `N`: `mutex = 1`, `empty = N`, `full = 0`.

| Productor | Consumidor |
|---|---|
| `wait(empty)` | `wait(full)` |
| `wait(mutex)` | `wait(mutex)` |
| agregar | sacar |
| `post(mutex)` | `post(mutex)` |
| `post(full)` | `post(empty)` |

Si se toma `mutex` **antes** que `empty` o `full`, hay deadlock.

## Threads

| Llamada | Qué hace |
|---|---|
| `pthread_create(&t, NULL, fn, arg)` | arranca `void *fn(void *)` |
| `pthread_join(t, &ret)` | espera a que termine |
| `pthread_mutex_lock`, `pthread_mutex_unlock` | entra y sale de la región crítica |
| `pthread_cond_wait(&c, &m)` | suelta el mutex y duerme; va siempre dentro de un `while` |

Los hilos comparten memoria global, heap y fds. Cada uno tiene su stack y sus registros. En Linux se compila con `gcc -pthread`.

## Shell

| Comando | Qué hace |
|---|---|
| `a \| b` | la salida de `a` entra en `b` |
| `cmd > f`, `>> f`, `< f` | pisar, agregar, leer |
| `cmd > f 2>&1` | salida y errores al mismo archivo |
| `cmd &`, `jobs`, `fg` | segundo plano, listarlos, traer uno |
| `ctrl+z`, `ctrl+c` | suspender, interrumpir |
| `ps aux`, `top` | ver procesos |
| `kill PID`, `kill -9 PID` | pedir que termine, matarlo |
| `lsof -p PID` | archivos abiertos de un proceso |
| `strace ./prog` | ver sus syscalls (Linux) |
| `$(cmd)` | usar la salida de un comando |
| `<(cmd)` | usar la salida como archivo: `diff <(ls a) <(ls b)` |
| `man 2 read`, `man 3 printf` | manual de syscalls, de funciones de biblioteca |
| `ctrl+r`, `!!`, `cd -` | buscar en el historial, repetir, volver a la carpeta anterior |

## Compilar y depurar

```bash
gcc -Wall -g prog.c -o prog
valgrind --leak-check=full ./prog   # memoria sin liberar
gdb ./prog                          # break main, run, next, step, print x, bt
```

---

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (SO)**

- [SysCall](SysCall.md) — qué es una syscall
- [Procesos](Procesos.md) — fork, exec y estados
- [PIPELINES](PIPELINES.md) — read, write, close y pipe
- [IPC](IPC.md) — memoria compartida, semáforos y deadlock
- [Threads](Threads.md) — hilos
- [Entorno de desarrollo](Entorno%20de%20desarrollo.md) — trucos de bash
- [Resumen SO](Resumen%20SO.md) — teoría de toda la materia

**Otras materias**

- **Protos**  [10. Protos - Sockets](10.%20Protos%20-%20Sockets.md) — usa estas mismas llamadas sobre sockets

<!-- notas-relacionadas:fin -->
