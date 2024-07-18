### Initial Setup
#### Install Dependencies
```bash
cd packages/satellite
yarn add three @react-three/fiber @react-three/drei @types/three

cd ../..
yarn install
yarn dev:satellite
```

### Creating the Earth
_Earth.tsx_
```ts
import { useLoader } from '@react-three/fiber';
import { TextureLoader } from 'three';
import earthMap from '../assets/earth.jpeg';

const Earth = () => {
	const texture = useLoader(TextureLoader, earthMap);
	return (
		<mesh>
			<sphereGeometry args={[1, 64, 64]} />
			<meshStandardMaterial map={texture} />
		</mesh>
	);
};

export default Earth;
```

_App.tsx_
```diff
import './App.css';
import { Canvas } from '@react-three/fiber';
+ import { OrbitControls } from '@react-three/drei';
+ import Earth from './components/Earth';

const App = () => {
	return (
		<Canvas shadows camera={{ position: [0, 0, 5], fov: 45 }}>
			{/* explain lighting */}
+			<ambientLight intensity={3} />
+			<Earth />
+			<OrbitControls
+				zoomSpeed={0.5}
+				minDistance={2}
+				maxDistance={100}
+				enablePan={false}
+			/>
		</Canvas>
	);
};
```
_Result_
<img width="1920" alt="image" src="https://github.com/user-attachments/assets/9e7f336f-4db4-4ff0-9645-ec7e8a04ed64">

### Adding the Satellites
_App.tsx_
```diff
import './App.css';
+ import * as THREE from 'three';
+ import { useRef } from 'react';
import { Canvas } from '@react-three/fiber';
import { OrbitControls } from '@react-three/drei';
import Earth from './components/Earth';
+ import Satellites from './components/Satellite/Satellites';
+ import { useTLEData } from './hooks/useTLEData';

const App = () => {
+	const meshRefs = useRef<THREE.InstancedMesh[]>([]);
+	const { leoTles, meoTles, heoTles, geoTles } = useTLEData();
	return (
		<Canvas shadows camera={{ position: [0, 0, 5], fov: 45 }}>
			<ambientLight intensity={3} />
			<Earth />
+			<>
+				<Satellites tles={heoTles!} color="#00FE26" meshRefs={meshRefs} />
+				<Satellites tles={geoTles!} color="#C27B80" meshRefs={meshRefs} />
+				<Satellites tles={meoTles!} color="#BF00BF" meshRefs={meshRefs} />
+				<Satellites tles={leoTles!} color="#59BFFF" meshRefs={meshRefs} />
+			</>
			<OrbitControls
				zoomSpeed={0.5}
				minDistance={2}
				maxDistance={100}
				enablePan={false}
			/>
		</Canvas>
	);
};
```
_Result_
<img width="1920" alt="image" src="https://github.com/user-attachments/assets/ab165b68-952f-4ef6-8ff3-f7f80915a76a">

### Satellite Interactivity
_SatelliteRaycaster.tsx_
```ts
import { useFrame, useThree } from '@react-three/fiber';
import * as THREE from 'three';
import { useCallback, useEffect } from 'react';
import { useSatelliteContext } from '../../context/useSatelliteContext';
import { Satellite } from './types';

interface SatelliteRaycasterProps {
	meshRefs: React.MutableRefObject<THREE.InstancedMesh[]>;
}

const SatelliteRaycaster = ({ meshRefs }: SatelliteRaycasterProps) => {
	const { camera, pointer, raycaster, gl } = useThree();
	const { setHoveredSatellite, setSelectedSatellite } = useSatelliteContext();

	const performRaycast = useCallback(
		(setSatellite: (satellite: Satellite | null) => void) => {
			raycaster.setFromCamera(pointer, camera);
			let found = false;

			{/* loops over the 4 meshRefs (leo, meo, heo and geo) */}
			for (let i = 0; i < meshRefs.current.length; i++) {
				const meshRef = meshRefs.current[i];
				if (meshRef) {
					{/* raycast happens here */}
					const intersects = raycaster.intersectObject(meshRef);
					if (intersects.length > 0) {
						{/* only need first hit */}
						const intersectedId = intersects[0].instanceId!;
						const intersectedSatellite =
							meshRef.userData.satellites[intersectedId];
						setSatellite(intersectedSatellite);
						found = true;
						break;
					}
				}
			}

			if (!found) {
				setSatellite(null);
			}
		},
		[camera, meshRefs, pointer, raycaster],
	);

	{/* perform raycast every frame for hover functionality */}
	useFrame(() => {
		performRaycast(setHoveredSatellite);
	});

	{/* perform raycast onMouseUp (or onMouseDown) for click functionality */}
	const handleMouseUp = useCallback(() => {
		performRaycast(setSelectedSatellite);
	}, [performRaycast, setSelectedSatellite]);

	{/* subscribe/unsubscribe to mouseup */}
	useEffect(() => {
		const domElement = gl.domElement;
		domElement.addEventListener('mouseup', handleMouseUp);
		return () => {
			domElement.removeEventListener('mouseup', handleMouseUp);
		};
	}, [gl.domElement, handleMouseUp]);

	return null;
};

export default SatelliteRaycaster;
```

_Result_
<img width="1920" alt="image" src="https://github.com/user-attachments/assets/8fbef33b-7d69-4c3f-8c41-228b45ad261b">

### Extra Sauce
#### Day/Night Cycle Shader
_Earth.tsx_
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
		<mesh>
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
_GeoOrbitLineRenderer.constants.tsx_
```ts
const EARTH_RADIUS = 6378.137 // earth radius in km
const GEO_ALTITUDE = EARTH_RADIUS + 35786; // geostationary orbit altitude in km

export const GEO_RADIUS = GEO_ALTITUDE / EARTH_RAD;
export const SEGMENTS = 128;
```
_GeoOrbitLineRenderer.tsx_
```ts
import { Line } from '@react-three/drei';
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