# Magazine Layout Component Library

## Base HTML Template (Overflow-Optimized)

```html
<!DOCTYPE html>
<html lang="zh-CN" class="">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Magazine Page - [Page Theme]</title>
<script src="https://cdn.tailwindcss.com"></script>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;700&family=Source+Han+Sans+CN:wght@300;400;700&display=swap" rel="stylesheet">
<script>
tailwind.config = { darkMode: 'class' }
</script>
<style>
body {
font-family: 'Source Han Sans CN', sans-serif;
font-weight: 300;
}
h1, h2, h3, blockquote {
font-family: 'Noto Serif SC', serif;
}
.magazine-page {
width: 700px;
height: 1160px;
background: #fefefe;
display: flex;
flex-direction: column;
overflow: hidden;
transition: background-color 0.3s, color 0.3s;
}
.dark .magazine-page { background: #1f2937; }
.dark p { color: #d1d5db; }
.dark h1, .dark h2, .dark h3 { color: #f9fafb; }
.dark blockquote { border-color: #4b5563; color: #d1d5db; }
.drop-cap::first-letter {
float: left; font-size: 4em; line-height: 0.8;
margin: 0.1em 0.1em 0 0; font-weight: 700;
font-family: 'Noto Serif SC', serif;
}
.breathing-space {
letter-spacing: 0.05em; line-height: 1.8;
}
</style>
</head>
<body class="bg-gray-200 dark:bg-gray-800 flex items-center justify-center min-h-screen p-4 md:p-8">
<article class="magazine-page shadow-2xl p-16">
<!-- Content goes here -->
</article>
</body>
</html>
```

## Typography Components

### Large Title Header

```html
<header class="mb-12 pb-8 border-b border-gray-200 dark:border-gray-700">
<h1 class="text-5xl font-bold leading-tight mb-4">
<span class="text-gray-400 dark:text-gray-500 text-3xl block">Chapter 01</span>
主标题文字
</h1>
<p class="text-xl text-gray-600 dark:text-gray-400 font-light">副标题或导语</p>
</header>
```

### Blockquote Emphasis

```html
<blockquote class="border-l-4 border-gray-800 dark:border-gray-400 pl-8 my-12 py-4">
<p class="text-2xl font-light italic leading-relaxed text-gray-700 dark:text-gray-300">
"重要引言文字"
</p>
<cite class="block mt-4 text-right text-gray-500 dark:text-gray-400">— 来源</cite>
</blockquote>
```

### Body Paragraphs

```html
<div class="prose prose-lg max-w-none breathing-space">
<p class="mb-6 drop-cap">
首段文字，首字下沉效果...
</p>
<p class="mb-6">
常规段落，保持优雅的行距和字距...
</p>
</div>
```

### Key Point Markers

```html
<span class="font-bold border-b-2 border-gray-800 dark:border-gray-300 pb-1">关键概念</span>

<p class="bg-gray-100 dark:bg-gray-800 px-6 py-4 rounded-lg font-medium text-gray-800 dark:text-gray-200">
需要突出的完整句子
</p>
```

### List Styling

```html
<ul class="space-y-4 my-8">
<li class="flex items-start">
<span class="text-2xl font-light text-gray-400 dark:text-gray-500 mr-4">01</span>
<p class="flex-1">第一要点的详细描述</p>
</li>
</ul>
```

### Image with Caption

```html
<figure class="my-12">
<img src="[IMAGE_URL]" alt="[Provide meaningful image description]" class="w-full h-auto shadow-md rounded-lg">
<figcaption class="text-center text-sm text-gray-500 dark:text-gray-400 mt-4 italic">图片标题或说明文字</figcaption>
</figure>
```

### Decorative Separator

```html
<div class="flex items-center my-12">
<div class="flex-1 h-px bg-gray-300 dark:bg-gray-700"></div>
<span class="px-4 text-gray-400 dark:text-gray-500">※</span>
<div class="flex-1 h-px bg-gray-300 dark:bg-gray-700"></div>
</div>
```

## Style Variations

### Classic Magazine Style
Features: Large titles, drop caps, column layout, serif fonts

### Minimalist Style
Features: Abundant whitespace, monochromatic, geometric

### Literary Journal Style
Features: Elegant serif, poetic whitespace, quotation decoration

### Modern Editorial Style
Features: Asymmetric, color blocks, dynamic flow

### Academic Paper Style
Features: Rigorous hierarchy, footnotes, structured
