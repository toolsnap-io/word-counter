# Word Counter 📊

Count words, characters, sentences, and paragraphs instantly. Essential tool for writers, students, and developers.

## ✨ Features

- **Word count** — Accurate word counting with smart delimiter detection
- **Character count** — Total characters with and without spaces
- **Sentence count** — Detect sentences by punctuation
- **Paragraph count** — Count text blocks separated by blank lines
- **Reading time** — Estimated reading duration (based on 200 WPM)
- **Speaking time** — Estimated speaking duration (based on 130 WPM)
- **Keyword density** — Top words/frequencies in your text
- **Live counting** — Results update as you type
- **Copy stats** — One-click copy of all statistics

## 🚀 Try It Online

👉 **[Use Word Counter on ToolSnap](https://risetop.top/word-counter.html)**

## 📖 Usage

1. Visit [risetop.top/word-counter.html](https://risetop.top/word-counter.html)
2. Type or paste your text
3. See real-time statistics in the sidebar
4. Check keyword density for SEO optimization

### Example

**Input:**
```
The quick brown fox jumps over the lazy dog. This is a sample text for word counting.
```

**Stats:**
```
Words:          17
Characters:     75
Characters (no spaces):  63
Sentences:      2
Paragraphs:     1
Reading time:   ~1 min
Speaking time:  ~8 sec
```

## 🔧 Use Cases

- **Writing** — Track word count for essays, articles, blog posts
- **Academic papers** — Meet word limits for assignments
- **Social media** — Stay within character limits (Twitter, LinkedIn)
- **SEO** — Optimize content length and keyword density
- **Translation** — Estimate cost by word count
- **Script writing** — Estimate speaking time for presentations

## 📋 Metrics

| Metric | Description |
|--------|-------------|
| Words | Space-separated tokens |
| Characters | Total character count |
| Characters (no spaces) | Letters, numbers, punctuation |
| Sentences | Ends with `.`, `!`, or `?` |
| Paragraphs | Blocks separated by blank lines |
| Reading time | 200 words per minute |
| Speaking time | 130 words per minute |
| Longest word | Length of the longest word |

## 🛠 Technical Details

- Unicode-aware word splitting via `Intl.Segmenter`
- Handles CJK text (Chinese, Japanese, Korean) correctly
- Real-time stats update with debounced input
- Keyword frequency analysis with stop-word filtering
- Zero dependencies, works offline

## 📄 License

MIT License — feel free to use in your projects.

---

**[ToolSnap](https://risetop.top)** — Free online tools for developers.
