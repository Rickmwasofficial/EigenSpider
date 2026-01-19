## EigenSpider

<img src="https://imgs.search.brave.com/ouqazUb-uOPigpz61Ymd_rSZqJ02RClwTbmbw_Ck1Ac/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly9tZWRp/YS5pc3RvY2twaG90/by5jb20vaWQvMjE3/NDgyMDY0OC92ZWN0/b3IvY3V0ZS1zbWls/aW5nLXNwaWRlci1v/bi1hLXdlYi1pbi1j/aGlsZGlzaC1zdHls/ZS12ZWN0b3ItaWxs/dXN0cmF0aW9uLmpw/Zz9zPTYxMng2MTIm/dz0wJms9MjAmYz1o/dFZ4OHE1SFBNV3ZH/ZkpNaDg2ak5jd3Ro/RWdMZEYzQkFuMGJG/WTNvc013PQ" width="250px" height="250px">

EigenSpider is a web crawler that is able to visit web pages and rank them based on their importance. This is an attempt in implementing a minimal version of Google's PageRank algorithm, atleast the initial version.

Research Paper: [The Anatomy of a Large-Scale Hypertextual Web Search Engine](https://snap.stanford.edu/class/cs224w-readings/Brin98Anatomy.pdf) - By Sergey Brin and Larry Page

## Intuition

We are treating the internet as a giant markov chain, where the different pages are the different states we have. The transitions are the hyperlinks that exist in a single page and we assign transition probabilities to each hyperlink.

<img src="https://imgs.search.brave.com/07lDr-fWoxw0YU4KDCxRF2dJXfeZuQWb7GioBrv1ERk/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly93d3cu/a2RudWdnZXRzLmNv/bS93cC1jb250ZW50/L3VwbG9hZHMvQ2Fw/dHVyYS1kZS1wYW50/YWxsYS0yMDI0LTA5/LTI3LWEtbGFzLTE2/LjQ2LjA1LnBuZw" width="300">

Page rank can be thought of as a model of a user interacting with the pages. Where we have a user who is randomly placed at a single webpage and clicks on one of the links without moving back. The probability that a user visits a page is its pagerank. We also have a damping factor "d" which simulates a situation where the user gets bored and searches for another new random page.
