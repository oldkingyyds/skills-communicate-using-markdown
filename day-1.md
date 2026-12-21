# Daily Learning

A short log of what I planned, what I changed, and what I checked.

## Morning Planning

<img alt="Cloudy morning" src="https://octodex.github.com/images/cloud.jpg" width="100" align="right">

- [ ] Check out the [github blog](https://github.blog/) for topic ideas.
- [ ] Learn about [GitHub Pages](https://skills.github.com/#first-day-on-github).
- [ ] Convert my first blog post into an actual webpage.

## Review

回顾下面的 [ffmpeg](https://www.ffmpeg.org) 示例时，我会先找出输入文件和输出文件，再看 `-vf` 后面有哪些处理步骤。把命令放进标记为 `bash` 的代码块，可以保留参数和引号，便于以后重新检查。

```bash
ffmpeg -i input.mp4 -vf "negate,hue=h=180,eq=contrast=1.2:saturation=1.1" output.mp4
```

在预览中，我还会确认代码块显示完整，没有把后面的正文一起包含进去。
