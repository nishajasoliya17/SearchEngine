Web Search Engine

A Java-based search engine that performs systematic web searches for user queries.
The system crawls web pages, processes and indexes content, and provides ranked search results with intelligent word suggestions.

Project Overview

This project simulates the core components of a real-world search engine:

Crawling web pages.

Parsing and storing content.

Indexing words efficiently.

Ranking pages based on relevance.

Providing word suggestions using edit distance.

The system ensures fast and accurate information retrieval through optimized data structures and algorithms.

Features

🌐 Web Crawler

Built using the jsoup library.

Crawls w3.org with a depth of 5.

Fetches URLs and extracts textual content.

Stores parsed data into a Trie structure.

🌳 Trie Data Structure

Efficient word storage and lookup.

Supports fast prefix-based searching.

Used for word suggestions and indexing.

🔍 Word Suggestions (Edit Distance)

Implements Edit Distance algorithm.

Suggests closest matching words for user queries.

Improves search accuracy by handling typos

📊 Page Ranking

Calculates importance of URLs.

Ranks pages based on frequency of words.

Returns most relevant results first.

🗂 Inverted Index using Hash Table

Implements inverted indexing.

Maps words to their relevant URLs.

Enables fast and efficient search retrieval.

🛠 Technologies Used

Java

jsoup library

Trie Data Structure

Hash Table

Edit Distance Algorithm

Inverted Index

Page Ranking Algorithm
