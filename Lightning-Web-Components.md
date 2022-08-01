Some theory
* Aura components can contain Lightning web components (but not vice versa!)

How to access data properties:
```

<lightning-button data-factor='2' onclick={handleFactor}></lightning-button>

handleFactor(event) {
    const factor = event.target.dataset.factor;
}
```

Send data with new CustomEvent - use object in the second parameter

```
new CustomEvent('eventname', {detail: {some data object}, bubbles: true})
```