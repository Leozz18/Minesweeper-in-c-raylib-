# Campo Minato

Prototipo in C dell'interfaccia di Campo Minato, realizzato con [raylib](https://www.raylib.com/) da Leonardo e Antonio.

> **Stato: incompleto.** Ci sono menu, impostazioni, suoni e griglia, ma non ancora la logica di gioco: mine, celle da scoprire, bandierine e vittoria o sconfitta.

## Cosa c'è

- Menu principale, schermata di gioco e impostazioni, gestiti con una macchina a stati
- Griglia 10×10 in una finestra 800×800
- Effetti sonori per tastiera e mouse
- Colore di sfondo casuale, modificabile dalle impostazioni

## Cosa manca

- Posizionamento casuale delle mine
- Scoperta delle celle e conteggio delle mine vicine
- Bandierine con il tasto destro
- Condizioni di vittoria e sconfitta

## Compilazione

Servono GCC e raylib.

```bash
git clone https://github.com/Leozz18/Minesweeper-in-c-raylib-.git
cd Minesweeper-in-c-raylib-
```

**Linux**

```bash
gcc main.c -o campo_minato -lraylib -lm -lpthread -ldl
./campo_minato
```

**Windows (MSYS2 MinGW64)**

```bash
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-raylib
gcc main.c -o campo_minato.exe -lraylib -lopengl32 -lgdi32 -lwinmm
./campo_minato.exe
```

Avvia il programma dalla cartella del repository: immagini e suoni vengono caricati da lì.

## Comandi

| Schermata | Tasto | Azione |
|-----------|-------|--------|
| Menu | `INVIO` | Apre la griglia |
| Menu | `I` | Apre le impostazioni |
| Impostazioni | `C` | Cambia il colore di sfondo |
| Impostazioni | `BACKSPACE` | Torna al menu |
| Tutte | `ESC` | Chiude il programma |

## Autori

- **Leonardo Oian** ([Leozz18](https://github.com/Leozz18))
- **Antonio** ([Antonio3732](https://github.com/Antonio3732))

## Licenza

Distribuito con licenza MIT. Vedi [LICENSE](LICENSE).
