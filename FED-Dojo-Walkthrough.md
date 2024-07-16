### Initial Setup
##### Install Dependencies
`yarn add three`
`yarn add fiber`
`yarn add drei`
##### App.tsx
```ts
import './App.css';
import { Canvas } from '@react-three/fiber';

const App = () => {
	return (
		<Canvas shadows camera={{ position: [0, 0, 5], fov: 45 }}>
			<></>
		</Canvas>
	);
};
```
### Creating the Earth
##### Earth.tsx
```ts
import { useLoader } from '@react-three/fiber';
import { TextureLoader } from 'three';
import earthMap from '../assets/earth.jpeg';

const Earth = () => {
	const texture = useLoader(TextureLoader, earthMap);
	return (
		<mesh castShadow receiveShadow>
			<sphereGeometry args={[1, 64, 64]} />
			<meshStandardMaterial map={texture} />
		</mesh>
	);
};

export default Earth;
```
##### App.tsx
```diff
import './App.css';
import { Canvas } from '@react-three/fiber';
+ import Earth from './components/Earth';
+ import { OrbitControls } from '@react-three/drei';

const App = () => {
	return (
		<Canvas shadows camera={{ position: [0, 0, 5], fov: 45 }}>
+			<ambientLight intensity={3} />
+			<Earth />
+			<OrbitControls
+				zoomSpeed={0.5}
+				minDistance={2}
+				maxDistance={100}
+				enablePan={false}
+				minPolarAngle={0}
+				maxPolarAngle={Math.PI}
+			/>
		</Canvas>
	);
};
```