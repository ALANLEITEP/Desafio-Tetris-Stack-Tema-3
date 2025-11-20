#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define TAM_FILA 5
#define TAM_PILHA 3

// -------------------------
// Definição da estrutura PECA
// -------------------------
typedef struct {
    char nome;  // Tipo da peça: I, O, T, L
    int id;     // ID único
} Peca;


// ----------------------------------
// Variável Global para gerar IDs
// ----------------------------------
int contadorID = 0;


// ----------------------------------
// Função que gera uma peça automaticamente
// ----------------------------------
Peca gerarPeca() {
    char tipos[] = {'I', 'O', 'T', 'L'};
    Peca p;
    p.nome = tipos[rand() % 4];
    p.id = contadorID++;
    return p;
}


// ======================================================
// FILA CIRCULAR
// ======================================================
typedef struct {
    Peca itens[TAM_FILA];
    int inicio;
    int fim;
    int tamanho;
} Fila;


// Inicializa fila circular
void inicializarFila(Fila *f) {
    f->inicio = 0;
    f->fim = 0;
    f->tamanho = 0;

    // Preenche fila com peças geradas automaticamente
    for (int i = 0; i < TAM_FILA; i++) {
        f->itens[f->fim] = gerarPeca();
        f->fim = (f->fim + 1) % TAM_FILA;
        f->tamanho++;
    }
}


// Verifica se fila está vazia
int filaVazia(Fila *f) {
    return f->tamanho == 0;
}


// Verifica se fila está cheia
int filaCheia(Fila *f) {
    return f->tamanho == TAM_FILA;
}


// Remove peça da frente da fila (dequeue)
Peca removerFila(Fila *f) {
    if (filaVazia(f)) {
        Peca vazio = {'-', -1};
        return vazio;
    }

    Peca p = f->itens[f->inicio];
    f->inicio = (f->inicio + 1) % TAM_FILA;
    f->tamanho--;

    return p;
}


// Adiciona nova peça automaticamente na fila (enqueue)
void adicionarFila(Fila *f) {
    if (!filaCheia(f)) {
        f->itens[f->fim] = gerarPeca();
        f->fim = (f->fim + 1) % TAM_FILA;
        f->tamanho++;
    }
}


// Acessa frente da fila
Peca frenteFila(Fila *f) {
    return f->itens[f->inicio];
}


// ======================================================
// PILHA
// ======================================================
typedef struct {
    Peca itens[TAM_PILHA];
    int topo;
} Pilha;


// Inicializa pilha
void inicializarPilha(Pilha *p) {
    p->topo = -1;
}


// Verifica se pilha está cheia
int pilhaCheia(Pilha *p) {
    return p->topo == TAM_PILHA - 1;
}


// Verifica se pilha está vazia
int pilhaVazia(Pilha *p) {
    return p->topo == -1;
}


// Push: adiciona peça na pilha
void push(Pilha *p, Peca x) {
    if (!pilhaCheia(p)) {
        p->itens[++p->topo] = x;
    }
}


// Pop: remove do topo
Peca pop(Pilha *p) {
    if (!pilhaVazia(p)) {
        return p->itens[p->topo--];
    }
    Peca vazio = {'-', -1};
    return vazio;
}


// Acessa topo
Peca topoPilha(Pilha *p) {
    return p->itens[p->topo];
}


// ======================================================
// EXIBIÇÃO COMPLETA DO ESTADO DO JOGO
// ======================================================
void exibirEstado(Fila *f, Pilha *p) {
    printf("\n===== ESTADO ATUAL =====\n\n");

    printf("Fila de peças:\t");
    int idx = f->inicio;
    for
