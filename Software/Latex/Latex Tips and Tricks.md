# Latex Tips and Tricks

## Side Captions

While there are packages to put captions on the sides of figures, such as `floatrow`, these packages often do not work with the standard `float` package. This is a _direct_ and _robust_ method to side-caption text.

```latex
\begin{figure}
    \begin{minipage}[c]{0.67\textwidth}
        \includegraphics[width=\textwidth]{2011-03-03}
    \end{minipage}\hfill
    \begin{minipage}[c]{0.3\textwidth}
        \caption{
            Example Caption.
        } \label{fig:03-03}
    \end{minipage}
\end{figure}
```

Answer from: [https://tex.stackexchange.com/a/29163](https://tex.stackexchange.com/a/29163)