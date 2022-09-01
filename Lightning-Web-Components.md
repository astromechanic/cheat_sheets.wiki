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

xml config
```
<targets>
        <target>lightningCommunity__Page</target>
        <target>lightningCommunity__Default</target>
        <target>lightning__RecordPage</target>
        <target>lightning__AppPage</target>
        <target>lightning__FlowScreen</target>
</targets>
```

```
<targetConfigs>
        <targetConfig targets="lightning__FlowScreen">
            <property name="cartId" type="String"  /> 
        </targetConfig>
    
</targetConfigs>
```
