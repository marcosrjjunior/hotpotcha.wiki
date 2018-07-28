Welcome to the hotpotcha wiki!

#### Record audio
```js
import {recordAudio, sleep} from '../../services/recordAudio.js'

recordAudio() {
	(async () => {
		const recorder = await recordAudio();
		recorder.start();
		await sleep(1000); 
		const audio = await recorder.stop();
		audio.play();
	})();
}

<button onClick={this.recordAudio}>Record</button>
```