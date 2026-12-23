---
title: "Exact guarantees and faster algorithms for k-rollercoasters"
collection: publications
date: 2026-12-22
type: conference
venue: "CPM'27"
year: 2027
bookfullname: "Proceedings of the 38th Annual Symposium on Combinatorial Pattern Matching"
coauthors: "Sungmin Kim and Florin Manea"
selected: false
toappear: true
pages: 
volume: 
month: 
paperurl: https://arxiv.org/abs/2611.26297
slidesurl:
codeurl:
---

## Definitions
<strong>Rollercoaster:</strong> 
let $k$ be an integer and $S$ be a permutation. A subsequence $R$ of $S$ is a $k$-rollercoaster if each maximal consecutive increase or decrease of $R$ have at least $k$ points.<br>
<strong>Extremal function $f_k(n)$:</strong>
Let $rc_k(S)$ be the length of the longest $k$-rollercoaster of $S$. The extremal function $f_k(n)$ is the minimum of $rc_k(S)$ over all sequences $S$ of length $n$.

## Summary of results
<ul>
<li> Exact characterization of $f_k(n)$, letting $q=k-1$:
    <ul>
        <li> $0$ when $0\le n\le q^2$, </li>
        <li> $2q-\lfloor \sqrt{2q^2-n} \rfloor$ when $q^2 < n < 2q^2$, </li>
        <li> $\lceil n/q \rceil$ when $2q^2 \le n$ </li>
    </ul>
</li>
<li> An $O(n \log f_k(n))$-time algorithm for computing a rollercoaster of length at least $f_k(n)$ for input sequences of length at least $q^2$ </li>
<li> An $O(n k \log k)$-time algorithm for computing the longest rollercoaster of an input sequence </li>
</ul>

<br>
<small>
<strong>Keywords</strong>
permutation, rollercoasters, extremal combinatorics
</small>
