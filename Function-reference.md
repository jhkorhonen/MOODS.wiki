Basic overview of MOODS functions.

# Python

## MOODS.tools

Helper functions for manipulating position weight matrices and sequences.

### Sequence functions

```python
MOODS.tools.flat_bg(alphabet_size)
MOODS.tools.bg_from_sequence_dna(seq, pseudocount)
MOODS.tools.snp_variants(seq)
```

### Matrix functions

```python
MOODS.tools.reverse_complement(matrix)
MOODS.tools.log_odds(matrix, background, pseudocount[, log_base])

MOODS.tools.threshold_from_p(matrix, background, pseudocount)
MOODS.tools.threshold_from_p_with_precision(matrix, background, pseudocount, precision) # in 1.9.4

MOODS.tools.max_score(matrix)
MOODS.tools.min_score(matrix)
MOODS.tools.max_delta(matrix)
```

### Higher-order matrix functions

Analogues of matrix functions for high-order PWMs. Same as standard matrix functions, but the size of the input alphabet is given as the last parameter (4 for DNA alphabet.) 

```python
MOODS.tools.reverse_complement(matrix, alphabet_size)
MOODS.tools.threshold_from_p(matrix, background, pseudocount, alphabet_size)
MOODS.tools.threshold_from_p_with_precision(matrix, background, pseudocount, precision, alphabet_size) # in 1.9.4

MOODS.tools.max_score(matrix, alphabet_size)
MOODS.tools.min_score(matrix, alphabet_size)

MOODS.tools.log_odds(matrix, low_order_terms, background, pseudocount, alphabet_size)
MOODS.tools.log_odds(matrix, low_order_terms, background, pseudocount, alphabet_size[, log_base])

```

## MOODS.parsers

Basic parsers for reading `.pfm` and `.adm` files. See [[file formats|Formats]]. The parsers either return the matrix as it is, or converted to log-likelihood scores.

### Standard PWMs

```python
MOODS.parsers.pfm(filename)
MOODS.parsers.pfm_to_log_odds(filename, background, pseudocount[, log_base])
```
   
### First-order PWMs
```python
MOODS.parsers.adm_to_log_odds(filename, background, pseudocount, alphabet_size, [, log_base])
MOODS.parsers.adm_1o_terms(filename, alphabet_size=4)
MOODS.parsers.adm_0o_terms(filename, alphabet_size=4)
```


### MOODS.scan

Actual scanning.


# C++

The C++ implementations of the functions for calling them directly from C++. The headers can be found in `moods_tools.h`, `moods_parsers.h` and `moods_scan.h`.

The function declarations can be found below for reference. Functionality is identical to the Python versions.

### moods_tools.h

```c++
    // background functions
    std::vector<double> flat_bg(const unsigned int alphabet_size);
    std::vector<double> bg_from_sequence_dna(const std::string &seq, const double ps);
    
    std::vector<MOODS::variant> snp_variants(const std::string &seq);
    
    // matrix transformations
    score_matrix reverse_complement(const score_matrix &mat);
    score_matrix log_odds(const score_matrix &mat, const std::vector<double> &bg, const double ps);
    score_matrix log_odds(const score_matrix &mat, const std::vector<double> &bg, const double ps, const double log_base);
    
    // threshold from p
    double threshold_from_p(const score_matrix &pssm, const std::vector<double> &bg, const double &p);
    double threshold_from_p_with_precision(const score_matrix &pssm, const std::vector<double> &bg, const double &p, const double precision);
    
    // min / max
    double max_score(const score_matrix &mat);
    double min_score(const score_matrix &mat);
    double min_delta(const score_matrix &mat);

    // high-order versions
    double max_score(const score_matrix &mat, const size_t a);
    double min_score(const score_matrix &mat, const size_t a);
    double threshold_from_p(const score_matrix &pssm, const std::vector<double> &bg, const double &p, const size_t a);
    double threshold_from_p_with_precision(const score_matrix &pssm, const std::vector<double> &bg, const double &p, const double precision, const size_t a);
    score_matrix reverse_complement(const std::vector<std::vector<double>> &mat, size_t a);
    score_matrix log_odds(const score_matrix &mat, const std::vector<std::vector<double> >& low_order_terms,
                          const std::vector<double> &bg, const double ps, const size_t a);
    score_matrix log_odds(const score_matrix &mat, const std::vector<std::vector<double> >& low_order_terms,
                          const std::vector<double> &bg, const double ps, const size_t a, const double log_base);

```

### moods_parsers.h

```c++
    score_matrix pfm(const std::string& filename);
    score_matrix pfm_to_log_odds(const std::string& filename, const std::vector<double> &bg, const double pseudocount, const double log_base = -1);
    
    score_matrix adm_1o_terms(const std::string& filename, const size_t a = 4);
    score_matrix adm_0o_terms(const std::string& filename, const size_t a = 4);
    
    score_matrix adm_to_log_odds(const std::string& filename, const std::vector<double> &bg, const double pseudocount, const size_t a = 4, const double log_base = -1);
```