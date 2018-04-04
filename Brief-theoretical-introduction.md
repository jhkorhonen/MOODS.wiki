## Position weight matrices

Position weight matrices (PWMs), also known position specific scoring matrices (PSSM) or weighted patterns, are a simple yet powerful model for sequence signals used in bioinformatics. They can be, for example, used to model <a href="http://en.wikipedia.org/wiki/Transcription_factor_binding_site">transcription factor binding sites</a> in DNA or other binding sites.

PWMs are obtained usually from empirically observed instances of binding sites by counting occurrences of symbols in different positions, represented as count or frequency matrices. For example, a count matrix could look like this (example from <a href="http://jaspar.genereg.net/">JASPAR database</a>):

![f1]
    $$
    \begin{array}{l}
    \text{ A } \\ \text{ C } \\ \text{ G } \\ \text{ T }
    \end{array}
    \left[\begin{array}{rrrrrrrrrr}
     0 &  3 & 79 & 40 & 66 & 48 & 65 & 11 & 65 &  0 \\
    94 & 75 &  4 &  3 &  1 &  2 &  5 &  2 &  3 &  3 \\
     1 &  0 &  3 &  4 &  1 &  0 &  5 &  3 & 28 & 88 \\
     2 & 19 & 11 & 50 & 29 & 47 & 22 & 81 &  1 &  6
    \end{array}\right]
    $$
    
    <p>MOODS by default can read matrix files in JASPAR count format (.pfm).</p>
    
    <h3>Log-odds scoring</h3>
    
    <p>By default, MOODS converts count matrices to <em>log-odds scoring matrices</em> that define a score against a DNA sequence; this is then used to identify putative sites matching the motif described by the matrix. Specifically, given $4 \times m$ count matrix $M$ and a background probability $\pi[a]$ for each nucleotide $a$, the counts are transformed to frequencies, possibly with added pseudocounts to smooth the distribution and to account for missing data, as

![f2]
    $$f[a, i] = \frac{M[a,i] + P \cdot \pi[a]}{\sum_{a}\bigl( M[a,i] + P \cdot \pi[a]\bigr)}\,,$$
    where $P$ is the multiplier for the pseudocounts (by default $P = 1$ in MOODS).
    </p>
    
    <p>The frequencies are then used to compute the <em>log-odds matrix</em> $L$ as 
    $$L[a, i] = \log\frac{f[a,i]}{\pi[a]}\,.$$
    For any length $m$ sequence $u$, the log-odds matrix $L$ defines a match score $W_L$ as 
    $$ W_L(u) = \sum_{i = 1}^m L[a,i] = \sum_{i = 1}^m \log\frac{f[a,i]}{\pi[a]}\,.$$
    Intuitively, this score compares the probability that the model specified by the original frequency matrix $f$ generated the sequence $u$ versus the probability that the background model $\pi$ generated $u$.
    </p>
    
    <h3>Finding score matrix matches</h3>
    
    <p>Given a scoring matrix $L$, obtained either using log-odds scoring as above or using some other scoring model, and a sequence $s = s_1 s_2 \dotsc s_n$, the specific task we consider is finding sequence positions $i$ such that the score given by the matrix exceeds some given threshold $T$, that is,
    $$ W_L(s_j s_{j+1} \dotsc s_{j+i-1}) = \sum_{i = 1}^m L[s_{j+i},j] \ge T\,.$$
    The idea is that these matches should correspond e.g. to putative transcription factor binding sites for the factor described by the original count matrix.
    </p>
    
    <p>The exact choice of the threshold $T$ obviously greatly affects the results. There are a couple of options for choosing the threshold; by default, MOODS assume that the threshold is given by a $p$-value $x$, and the actual threshold $T$ is chosen so that the probability that the background distribution $\pi$ generates a sequence $u$ of length $m$ with score $W_L(u) \ge T$ is $p$. Alternatively, the score threshold can be set heuristically to some suitable value.</p>
    
    <h3>MOODS workflow overview</h3>
    
    <p>When called with default settings, MOODS performs the following steps; the model parameters can be changed as desired, as can be the entire scoring model.</p>
    
    <div style="background-color:#EAEAEA;padding:1em;border-left:5px solid gray">
    <p><strong>Input:</strong> A DNA sequence $s$, count matrices $M_1, M_2, \dotsc, M_k$ and $p$-values $x_1, x_2, \dotsc, x_k$.</p>
    
    <ol>
        <li style="margin: 0.2em 0;">Estimate the background distribution $\pi$ from the sequence (pseudocount $P = 1$ is added to all counts).</li>
        <li style="margin: 0.2em 0;">Transform each count matrix $M_i$ to log-odds scoring matrix $L_i$ using scoring model described above (with pseudocount multiplier $P = 1$.)</li>
        <li style="margin: 0.2em 0;">For each matrix $L_i$, compute the threshold $T_i$ corresponding to the $p$-value $x_i$.</li>
        <li style="margin: 0.2em 0;">For each matrix $L_i$, find sequence positions $j$ such that $ W_{L_i}(s_j s_{j+1} \dotsc s_{j+i-1}) \ge T_i\,.$ </li>
    </ol>
</div>
    
    <p>In particular, Step 4 is performed simultaneously for all matrices using high-performance string matching algorithms, meaning that MOODS scales well even with hundreds of matrices and chromosome-sized sequences; see <a href="http://cs.helsinki.fi/u/prastas/pdf/BIRD-fullC.pdf">Pizzi et al. (2011)</a> for details on the algoritmic side.</p>


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\begin{array}{l} \text{ A } \\ \text{ C } \\ \text{ G } \\ \text{ T } \end{array} \left[\begin{array}{rrrrrrrrrr} 0 &  3 & 79 & 40 & 66 & 48 & 65 & 11 & 65 &  0 \\ 94 & 75 &  4 &  3 &  1 &  2 &  5 &  2 &  3 &  3 \\ 1 &  0 &  3 &  4 &  1 &  0 &  5 &  3 & 28 & 88 \\ 2 & 19 & 11 & 50 & 29 & 47 & 22 & 81 &  1 &  6 \end{array}\right]
[f2]: https://chart.googleapis.com/chart?cht=tx&chl=f[a,i]=\frac{M[a,i]%2BP\cdot\pi[a]}{\sum_{a}\bigl(M[a,i]%2B\pi[a]\bigr)}