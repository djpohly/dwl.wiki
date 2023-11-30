### Description
Allow dwl to execute commands from autostart array in your config.h file. And when you exit dwl all processes from autostart array will be killed. 

**Note:** Commands from array are executed using execvp(). So if you need to execute shell command you need to prefix it with "sh", "-c" (change sh to any shell you like).

### Example
```c
static const char *const autostart[] = {
	"foot", "--server", NULL,
	"fnott", NULL,
	NULL
};
```

### Download
- [2023-11-30](https://raw.githubusercontent.com/NF02/dwl/main/patch/autostart.patch)
- [2023-10-15](https://github.com/djpohly/dwl/compare/main...nakibrayan3:dwl:update-autostart-patch.patch)
- [2023-08-22](https://github.com/djpohly/dwl/compare/main...sevz17:autostart.patch)
- [v0.4](https://github.com/djpohly/dwl/compare/main...dm1tz:04-autostart.patch)
- [wlroots-next 2022-12-05](https://github.com/djpohly/dwl/compare/wlroots-next...sevz17:autostart-wlroots-next.patch)
- [v0.4-rc1](https://github.com/djpohly/dwl/compare/main...dm1tz:04rc1-autostart.patch)
- [v0.3.1](https://pastebin.com/raw/09Lmaew7)

### Authors
- [sevz](https://github.com/sevz17)
- [Rayan Nakib](https://nakibrayan2.pages.dev)
- [NFVblog](https://github.com/nf02)