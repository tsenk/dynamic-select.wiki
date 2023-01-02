Most probably, you will want to choose the ValidatedSelectionOrder. Because it offers the Ok class which, allows you to validate the current choice path for submitting. If you chose the simpler SelectionOrder, which doesent offer any validation at all, please continue with [SelectionOrder page](https://github.com/tskozel/dynamic-select/wiki/SelectionOrder).

***

Let's take an example:<br>
We have defined a form with 2 selects, id'd `example` and `example-two`.
We add our starting options to the first select, later, we will add it to the Choice classes in the shifts.
```html
<form>
    <select id="example">
        <option value="1">1</option>
        <option value="2">2</option>
    </select>
    <select id="example-two"></select>
</form>
```
<br>

> We will construct the object in separate steps for the sake of readability of this page, but feel free to do it all at once.

```js
shifts = {};
```

Now, we start constructing the shifts. Let's start with the first half - `select_elem`.<br>
You will see the selects defined under number keys, but you can name them whatever you want. It works like an id for yourself, and it's not used anywhere else than your code. I suggest though, to name it something simple and repeating for every one of them.<br>
The selects will work in the order you put them in the `select_elem` part of shifts.
```js
shifts.select_elem = {
    1: window.document.getElementById("example"),
    2: window.document.getElementById("example-two")
}
```
Now, we just need to make the `events` part as a framework for our instructions later.<br>
```js
shifts.events = {
    1: {},
    2: {}
}
```
As part of our example, let's make some example instructions for the library so the selects work something like this:
* If i select 1 or 2, it adds 2 to my second select.
> There comes a catch right now but I will show that to you later.

* If i select `2` in the second select while coming from `1` in the first select, it will print out `123`.
* If i select `2` in the second select while coming from `2` in the first select, it will print out `112233`.

This would be a lot of work to do manually with events, but luckily we have the library here!<br>
Let's start with making the first instruction.
```js
shifts.events["1"]["1"] = [new Choice(shifts.select_elem["2"], "2", "2 (1)")];
shifts.events["1"]["2"] = [new Choice(shifts.select_elem["2"], "2", "2 (2)")];
```
It works like this:<br>
Remember how we added the ids into `events`? Now, we are defining the html `value` of what we chose in the first select as an array of Choice classes.<br>
Let's explain the Choice class now. A Choice takes the reference to the select it should add to, what the choice it will add should look like and the html `value` of that choice.
It looks something like this:
```js
new Choice(
    shifts.select_elem["2"] /* select_elem.(our id) is reference to the <select> */,
    "2" /* We show "2" as the new choice in the select */,
    "2 (1)" /* We make the html value of the choice "2 (1)" */
);
```
Now, here comes the catch:<br>
See how we made the last value `2 (1)` and not `2`?
We use that as a unique identificator if there are more ways you to get this choice in the the same select.<br><br>
If you are absolutely sure that no two ways lead to any shared choices in the same select then you can just repeat the same value as the actual. That means use the 2nd argument as the 3rd also.<br><br>

Let's now make the last two instructions. A new class comes into play now.
```js
shifts.events["2"]["21"] = [new Ok(() => console.log("123"), () => {})];
shifts.events["2"]["22"] = [new Ok(() => console.log("112233"), () => {})];
```
The Ok class takes two arguments: func, and the destructor.<br>
Func is a function ran after the Ok is found; that means after the selection that leads to this Ok class is done. Destructor is a function ran when the selection that leads to this Ok is disrupted. That means that i select something in a previous select and the select with the Ok class is defaultly cleared.<br>
Commonly, this would be used to hide and show the submit button, but here we use it to print something depending on the choice.<br><br>

Now, let's all put it to work!
```js
const ds = new ValidatedSelectionOrder(shifts);
```
It now works all by itself, that's it!
***
If we now gather all the code we needed, it looks something like this:
```js
const shifts = {
  select_elem: {
    1: window.document.getElementById("example"),
    2: window.document.getElementById("example-two")
  },
  events: {
    1: {}
  }
};

shifts.events["1"]["1"] = [new Choice(shifts.select_elem["2"], "2", "21")];
shifts.events["1"]["2"] = [new Choice(shifts.select_elem["2"], "2", "22")];
shifts.events["2"]["21"] = [new Ok(() => console.log("123"), () => {})];
shifts.events["2"]["22"] = [new Ok(() => console.log("112233"), () => {})];

const ds = new ValidatedSelectionOrder(shifts);
```