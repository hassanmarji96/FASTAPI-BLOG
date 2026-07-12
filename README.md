# Progetto FASTAPI
Questo progetto è stato creato per imparare a costruire API utilizzando Python, con il framework di FASTAPI
Il progetto tratterà la costruzione e la gestione di un semplice blog, con le classiche CRUD operations. 

# Getting Started
Per creare il progetto si deve utilizzare **uv**. UB è un package e progect manager scritto in Rust, e serve per la sostituzione dei toolchain utilizzata con pip, pip-tools etc.. in una singola command line tool, risultando molto più veloce ed efficiente.

Per creare la workspace di lavoro, utilizzo il comando `uv init nomeProgetto`. Successivamente, una volta creata la workspace, devo installare FastAPI con tutte le sue librerie di default utilizzando il comando `uv add "fastapi[standard]"` (Funziona in tutti i terminal).
