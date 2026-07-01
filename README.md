# ReactJS CountUp

A configurable React component wrapper around [CountUp.js](https://inorganik.github.io/countUp.js/).

## Installation

```bash
npm install reactjs-countup
```

or

```bash
yarn add reactjs-countup
```

## Usage

```js
import CountUp from 'reactjs-countup';
```

### Simple example

```js
<CountUp end={100} />
```

This will start a count up transition from `0` to `100` on render.

### Render prop example

```js
<CountUp
  start={-875.039}
  end={160527.012}
  duration={2.75}
  separator=" "
  decimals={4}
  decimal=","
  prefix="EUR "
  suffix=" left"
  onEnd={() => console.log('Ended! 👏')}
  onStart={() => console.log('Started! 💨')}
>
  {({ countUpRef, start }) => (
    <div>
      <span ref={countUpRef} />
      <button onClick={start}>Start</button>
    </div>
  )}
</CountUp>
```

> Tip: If you need to start the render prop component immediately, you can set `delay={0}`.

### More examples

#### Manually start with render prop

```js
<CountUp start={0} end={100}>
  {({ countUpRef, start }) => (
    <div>
      <span ref={countUpRef} />
      <button onClick={start}>Start</button>
    </div>
  )}
</CountUp>
```

#### Autostart with render prop

```js
<CountUp start={0} end={100} delay={0}>
  {({ countUpRef }) => (
    <div>
      <span ref={countUpRef} />
    </div>
  )}
</CountUp>
```

Note that `delay={0}` will automatically start the count up.

#### Delay start

```js
<CountUp delay={2} end={100} />
```

### Hook

#### Simple example

```js
import { useCountUp } from 'reactjs-countup';

const SimpleHook = () => {
  useCountUp({ ref: 'counter', end: 1234567 });
  return <span id="counter" />;
};
```

#### Complete example

```js
import { useCountUp } from 'reactjs-countup';

const CompleteHook = () => {
  const countUpRef = React.useRef(null);
  const { start, pauseResume, reset, update } = useCountUp({
    ref: countUpRef,
    start: 0,
    end: 1234567,
    delay: 1000,
    duration: 5,
    onReset: () => console.log('Resetted!'),
    onUpdate: () => console.log('Updated!'),
    onPauseResume: () => console.log('Paused or resumed!'),
    onStart: ({ pauseResume }) => console.log(pauseResume),
    onEnd: ({ pauseResume }) => console.log(pauseResume),
  });
  return (
    <div>
      <div ref={countUpRef} />
      <button onClick={start}>Start</button>
      <button onClick={reset}>Reset</button>
      <button onClick={pauseResume}>Pause/Resume</button>
      <button onClick={() => update(2000)}>Update to 2000</button>
    </div>
  );
};
```

## API

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `className` | `string` | | CSS class name of the span element (not applied with render props) |
| `decimal` | `string` | `.` | Decimal character |
| `decimals` | `number` | `0` | Number of decimal places |
| `delay` | `number` | `null` | Delay in seconds before starting (`delay={0}` auto-starts) |
| `duration` | `number` | `2` | Duration in seconds |
| `end` | `number` | | Target value |
| `prefix` | `string` | | Static text before the value |
| `redraw` | `boolean` | `false` | Force transition on every update |
| `preserveValue` | `boolean` | `false` | Start next animation from previous end value |
| `separator` | `string` | | Thousands separator character |
| `start` | `number` | `0` | Initial value |
| `plugin` | `CountUpPlugin` | | Plugin for alternate animations |
| `startOnMount` | `boolean` | `true` | Start counter on mount (hook only) |
| `suffix` | `string` | | Static text after the value |
| `useEasing` | `boolean` | `true` | Enable easing |
| `useGrouping` | `boolean` | `true` | Group with separator |
| `useIndianSeparators` | `boolean` | `false` | Indian grouping (1,00,000) |
| `easingFn` | `function` | `easeInExpo` | Easing function |
| `formattingFn` | `function` | | Custom number formatting |
| `enableScrollSpy` | `boolean` | | Start animation when target is in view |
| `scrollSpyDelay` | `number` | | Delay (ms) after target comes into view |
| `scrollSpyOnce` | `boolean` | | Run scroll spy only once |
| `onEnd` | `function` | | Callback on transition end |
| `onStart` | `function` | | Callback on transition start |
| `onPauseResume` | `function` | | Callback on pause or resume |
| `onReset` | `function` | | Callback on reset |
| `onUpdate` | `function` | | Callback on update |

### Render props

| Prop | Type | Description |
|------|------|-------------|
| `countUpRef` | `React.RefObject` | Ref to attach CountUp instance to an element |
| `pauseResume` | `() => void` | Pauses or resumes the transition |
| `reset` | `() => void` | Resets to initial value |
| `start` | `() => void` | Starts or restarts the transition |
| `update` | `(newEnd: number?) => void` | Updates to a new end value |

## Examples

### Scroll spy

```js
import CountUp, { useCountUp } from 'reactjs-countup';

export default function App() {
  useCountUp({
    ref: 'counter',
    end: 1234567,
    enableScrollSpy: true,
    scrollSpyDelay: 1000,
  });

  return (
    <div>
      <div style={{ height: '100vh' }} />
      <CountUp end={100} enableScrollSpy />
      <span id="counter" />
    </div>
  );
}
```

### Accessibility

```js
import CountUp, { useCountUp } from 'reactjs-countup';

export default function App() {
  const [loading, setLoading] = React.useState(false);

  return (
    <>
      <CountUp
        end={123457}
        duration={3}
        onStart={() => setLoading(true)}
        onEnd={() => setLoading(false)}
        containerProps={{ 'aria-busy': loading }}
      />
    </>
  );
}
```

### Plugin usage

```js
import { Odometer } from 'odometer_countup';
import { useCountUp } from 'reactjs-countup';

export default function App() {
  useCountUp({ ref: 'counter', end: 1234567, plugin: Odometer });
  return <span id="counter" />;
}
```

## License

MIT
