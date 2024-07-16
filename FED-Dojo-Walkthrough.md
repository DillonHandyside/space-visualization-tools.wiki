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

### Extra Sauce
#### Day/Night Cycle Shader
##### Earth.tsx
```diff
import { useLoader } from '@react-three/fiber';
import { TextureLoader } from 'three';
import earthMap from '../assets/earth.jpeg';
+import earthDarkMap from '../assets/earthDark.jpeg';
+import { fragmentShader, vertexShader } from './Earth.constants';

const Earth = () => {
-	const texture = useLoader(TextureLoader, earthMap);
+	const dayTexture = useLoader(TextureLoader, earthMap);
+	const nightTexture = useLoader(TextureLoader, earthDarkMap);
	return (
		<mesh castShadow receiveShadow>
			<sphereGeometry args={[1, 64, 64]} />
-			<meshStandardMaterial map={texture} />
+			<shaderMaterial
+				vertexShader={vertexShader}
+				fragmentShader={fragmentShader}
+				uniforms={{
+					dayTexture: { value: dayTexture },
+					nightTexture: { value: nightTexture },
+					lightDirection: { value: new Vector3(5, 3, 5).normalize() }
+				}}
+			/>
		</mesh>
	);
};

export default Earth;
```
#### Geostationary Orbit Line
##### GeoOrbitLineRenderer.constants.tsx
```ts
const EARTH_RADIUS = 6378.137 // earth radius in km
const GEO_ALTITUDE = EARTH_RADIUS + 35786; // geostationary orbit altitude in km

export const GEO_RADIUS = GEO_ALTITUDE / EARTH_RAD;
export const SEGMENTS = 128;
```
##### GeoOrbitLineRenderer.tsx
```ts
import { Line } from '@react-three.drei';
import { useMemo } from 'react';
import * as THREE from 'three';
import { GEO_RADIUS, SEGMENTS } from './GeoOrbitLineRenderer.constants';

const GeoOrbitLineRenderer = () => {
	const getPoints = () => {
		const pts = []
		for (let i = 0; i <= SEGMENTS; i++) {
			const theta = (i / SEGMENTS) * Math.PI * 2;
			pts.push(
				new THREE.Vector3(
					GEO_RADIUS * Math.cos(theta),
					0,
					GEO_RADIUS * Math.sin(theta),
				),
			);
		}
		return pts;
	};

	return <Line points={getPoints()} lineWidth={0.3} />;
};

export default GeoOrbitLineRenderer;
```