# Draft

* [Figma](https://www.figma.com/design/jf1ZwhqD8jx8m4m9xOvtPL/ft_transcendence?node-id=0-1&t=L5lkeYRkdEACOUb2-0)

# Resources

* [Can i use](https://caniuse.com/)
* [Bootstrap features examples](https://getbootstrap.com/docs/5.3/examples/#snippets)
* [Drop down menu JS - Bootstrap](https://getbootstrap.com/docs/3.3/javascript/#dropdowns)
* [What's available with bootstrap ?](https://getbootstrap.com/docs/5.0/examples/cheatsheet/)
* [Test out the front on different resolutions](https://imvenx.github.io/multiglancer/#/)

# onPageChange Event
```js
function onPageChange(e) {
	console.log('page changed!')
	e.srcElement.removeEventListener('pagechange', onPageChange);
}

document.getElementById('content').addEventListener('pagechange', onPageChange);
```