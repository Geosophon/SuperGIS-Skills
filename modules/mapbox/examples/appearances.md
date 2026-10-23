# Use appearances to toggle icons and text on user interaction

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/appearances.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Use appearances to toggle icons and text on user interaction

This example shows how to use appearances in a symbol layer to define styling for different feature states. When the user hovers/clicks a map marker, the feature state for the corresponding feature is updated, the active appearance is changed and the properties defined in it applied. Clicking on the map when there's no marker selected will remove all feature states, returning to the initial state.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Use appearances to toggle icons and text on user interaction</title>
<meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no">
<link href="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.css" rel="stylesheet">
<script src="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.js"></script>
<style>
body { margin: 0; padding: 0; }
#map { position: absolute; top: 0; bottom: 0; width: 100%; }
</style>
</head>
<body>
<div id="map"></div>

<script>
    const map = new mapboxgl.Map({
        // TO MAKE THE MAP APPEAR YOU MUST
        // ADD YOUR ACCESS TOKEN FROM
        // https://account.mapbox.com
        accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
        container: 'map',
        // Choose from Mapbox's core styles, or make your own style with Mapbox Studio
        style: 'mapbox://styles/mapbox/standard',
        // Disable the POI labels to only show the ones we will import
        config: {
            basemap: {
                showPointOfInterestLabels: false
            }
        },
        zoom: 15.5,
        center: [1.8447281852, 42.10025506]
    });

    // Wait until the map has finished loading.
    map.on('load', () => {
        // Load an image for every feature state.
        // When all images are loaded, add the layer to the map
        const numIconsToLoad = 4;
        let numIconsLoaded = 0;
        map.loadImage('/mapbox-gl-js/assets/hotel.png', (error, image) => {
            if (error) throw error;

            map.addImage('hotel', image);
            numIconsLoaded++;
            if (numIconsLoaded === numIconsToLoad) addLayer();
        });

        map.loadImage(
            '/mapbox-gl-js/assets/hotel-active.png',
            (error, image) => {
                if (error) throw error;

                map.addImage('hotel-active', image);
                numIconsLoaded++;
                if (numIconsLoaded === numIconsToLoad) addLayer();
            }
        );

        map.loadImage(
            '/mapbox-gl-js/assets/hotel-clicked.png',
            (error, image) => {
                if (error) throw error;

                map.addImage('hotel-clicked', image);
                numIconsLoaded++;
                if (numIconsLoaded === numIconsToLoad) addLayer();
            }
        );

        map.loadImage(
            '/mapbox-gl-js/assets/hotel-hover.png',
            (error, image) => {
                if (error) throw error;

                map.addImage('hotel-hover', image);
                numIconsLoaded++;
                if (numIconsLoaded === numIconsToLoad) addLayer();
            }
        );

        map.addSource('points', {
            type: 'geojson',
            data: getGeoJSONData()
        });
    });

    function addLayer() {
        // Add a layer to show an icon on every point.
        map.addLayer({
            'id': 'points',
            'type': 'symbol',
            'source': 'points',
            // Define layout and paint properties for the default appearance of symbols in this layer
            'layout': {
                'icon-allow-overlap': true,
                'icon-image': 'hotel',
                'icon-size': 0.75,
                'text-field': ['get', 'name'],
                'text-font': ['DIN Pro Medium', 'Arial Unicode MS Regular'],
                'text-size': 12,
                'text-offset': [0, 1.2],
                'text-anchor': 'top',
                'text-allow-overlap': true
            },
            'paint': {
                'text-color': '#333333',
                'text-halo-color': '#ffffff',
                'text-halo-width': 1,
                'icon-translate': [0, 0],
                'text-translate': [0, 0]
            },
            'appearances': [
                {
                    'name': 'clicked',
                    'condition': [
                        'boolean',
                        ['feature-state', 'currentlySelected'],
                        false
                    ],
                    'properties': {
                        // These properties will be used when the currentlySelected feature state is active
                        'icon-image': 'hotel-active',
                        'icon-translate': [0, -12],
                        'text-translate': [0, -12],
                        'text-color': '#4264fb',
                        'text-halo-color': '#c0caff',
                        'text-halo-width': 2
                    }
                },
                {
                    'name': 'hovered',
                    'condition': ['boolean', ['feature-state', 'hover'], false],
                    'properties': {
                        // These properties will be used when the hover feature state is active and currentlySelected is not
                        'icon-image': 'hotel-hover',
                        'icon-translate': [0, -8],
                        'text-translate': [0, -8],
                        'text-color': '#d06000'
                    }
                },
                {
                    'name': 'has-been-clicked',
                    'condition': [
                        'boolean',
                        ['feature-state', 'hasBeenClicked'],
                        false
                    ],
                    'properties': {
                        // These properties will be used then the hasBeenClicked feature state is active and neither hover nor currentlySelected are
                        'icon-image': 'hotel-clicked',
                        'icon-opacity': 0.45,
                        'text-opacity': 0.45
                    }
                }
            ]
        });

        // Store the currently selected feature and the features that have been
        // selected some time
        let selectedFeature = null;
        const clickedFeatures = [];

        // When the mouse hovers over the feature we set the hover feature state to true
        // and change the pointer
        map.addInteraction('hover-in', {
            type: 'mouseenter',
            target: { layerId: 'points' },
            handler: (e) => {
                map.setFeatureState(e.feature, { hover: true });
                map.getCanvas().style.cursor = 'pointer';
            }
        });

        // When the mouse hovers outside the feature we set the hover feature state to false
        // and change the pointer
        map.addInteraction('hover-out', {
            type: 'mouseleave',
            target: { layerId: 'points' },
            handler: (e) => {
                map.setFeatureState(e.feature, { hover: false });
                map.getCanvas().style.cursor = '';
            }
        });

        // When the mouse is clicked on a feature we set the currentlySelected feature state to true,
        // unselect the previous select one if any and store this feature both as the selected feature
        // and in the list of features that have been selected
        map.addInteraction('click', {
            type: 'click',
            target: { layerId: 'points' },
            handler: (e) => {
                // If we click on a feature and there was some of it selected, we first
                // deselect that one
                if (selectedFeature) {
                    map.setFeatureState(selectedFeature, {
                        currentlySelected: false
                    });
                }
                // We store this feature as the currently selected feature and in the list
                // of feature that have been selected
                selectedFeature = e.feature;
                clickedFeatures.push(e.feature);
                map.setFeatureState(e.feature, {
                    currentlySelected: true,
                    hasBeenClicked: true
                });
            }
        });

        // When the mouse is clicked outside of any feature, we unselect the currently selected feature if
        // there's any or remove all features from the list of feature that have been selected to get back
        // to the initial state
        map.addInteraction('map-click', {
            type: 'click',
            handler: () => {
                // When we click on the map we unselect the currently selected feature
                // If there was none selected we reset the state of all features to the default one
                if (selectedFeature) {
                    map.setFeatureState(selectedFeature, {
                        currentlySelected: false
                    });
                    selectedFeature = null;
                } else {
                    clickedFeatures.forEach((f) => {
                        map.setFeatureState(f, { hasBeenClicked: false });
                    });
                    clickedFeatures.length = 0;
                }
            }
        });
    }

    function getGeoJSONData() {
        return {
            'type': 'FeatureCollection',
            'features': [
                {
                    'type': 'Feature',
                    'id': 1,
                    'properties': {
                        'name': 'Hotel Berguedà'
                    },
                    'geometry': {
                        'coordinates': [1.8452993238082342, 42.100164223399275],
                        'type': 'Point'
                    }
                },
                {
                    'type': 'Feature',
                    'id': 2,
                    'properties': {
                        'name': 'Hotel Andorra'
                    },
                    'geometry': {
                        'coordinates': [1.8438590191857145, 42.1004178052402],
                        'type': 'Point'
                    }
                },
                {
                    'type': 'Feature',
                    'id': 3,
                    'properties': {
                        'name': 'Hotel Catalunya'
                    },
                    'geometry': {
                        'coordinates': [1.844225198327564, 42.10130533369667],
                        'type': 'Point'
                    }
                },
                {
                    'type': 'Feature',
                    'id': 4,
                    'properties': {
                        'name': 'Hotel Cervol'
                    },
                    'geometry': {
                        'coordinates': [1.8443594640122, 42.0990955459275],
                        'type': 'Point'
                    }
                },
                {
                    'type': 'Feature',
                    'id': 5,
                    'properties': {
                        'name': 'Hotel Estel'
                    },
                    'geometry': {
                        'coordinates': [1.8449697625811154, 42.09869705141318],
                        'type': 'Point'
                    }
                },
                {
                    'type': 'Feature',
                    'id': 6,
                    'properties': {
                        'name': 'Hotel Europa'
                    },
                    'geometry': {
                        'coordinates': [1.8471058075726603, 42.09978384873651],
                        'type': 'Point'
                    }
                },
                {
                    'type': 'Feature',
                    'id': 7,
                    'properties': {
                        'name': 'Hotel Queralt'
                    },
                    'geometry': {
                        'coordinates': [1.8455739474818813, 42.10182152060625],
                        'type': 'Point'
                    }
                },
                {
                    'type': 'Feature',
                    'id': 8,
                    'properties': {
                        'name': 'Hotel Núria'
                    },
                    'geometry': {
                        'coordinates': [1.8427787800360136, 42.10039061289771],
                        'type': 'Point'
                    }
                },
                {
                    'type': 'Feature',
                    'id': 9,
                    'properties': {
                        'name': 'Hotel Patum'
                    },
                    'geometry': {
                        'coordinates': [1.8433280487479635, 42.0994396753579],
                        'type': 'Point'
                    }
                }
            ]
        };
    }
</script>

</body>
</html>
```

**React**

```jsx
import React, { useEffect, useRef } from 'react';
import * as mapboxgl from 'mapbox-gl/esm';

import 'mapbox-gl/dist/mapbox-gl.css';

const MapboxExample = () => {
  const mapContainerRef = useRef();
  const mapRef = useRef();

  useEffect(() => {
    mapRef.current = new mapboxgl.Map({
      // TO MAKE THE MAP APPEAR YOU MUST
      // ADD YOUR ACCESS TOKEN FROM
      // https://account.mapbox.com
      accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
      container: mapContainerRef.current,
      style: 'mapbox://styles/mapbox/standard',
      // Disable the POI labels to only show the ones we will import
      config: {
        basemap: {
          showPointOfInterestLabels: false
        }
      },
      zoom: 15.5,
      center: [1.8447281852, 42.10025506]
    });

    // Wait until the map has finished loading.
    mapRef.current.on('load', () => {
      // Load an image for every feature state.
      // When all images are loaded, add the layer to the map
      const numIconsToLoad = 4;
      let numIconsLoaded = 0;
      mapRef.current.loadImage(
        '/mapbox-gl-js/assets/hotel.png',
        (error, image) => {
          if (error) throw error;

          mapRef.current.addImage('hotel', image);
          numIconsLoaded++;
          if (numIconsLoaded === numIconsToLoad) addLayer();
        }
      );

      mapRef.current.loadImage(
        '/mapbox-gl-js/assets/hotel-active.png',
        (error, image) => {
          if (error) throw error;

          mapRef.current.addImage('hotel-active', image);
          numIconsLoaded++;
          if (numIconsLoaded === numIconsToLoad) addLayer();
        }
      );

      mapRef.current.loadImage(
        '/mapbox-gl-js/assets/hotel-clicked.png',
        (error, image) => {
          if (error) throw error;

          mapRef.current.addImage('hotel-clicked', image);
          numIconsLoaded++;
          if (numIconsLoaded === numIconsToLoad) addLayer();
        }
      );

      mapRef.current.loadImage(
        '/mapbox-gl-js/assets/hotel-hover.png',
        (error, image) => {
          if (error) throw error;

          mapRef.current.addImage('hotel-hover', image);
          numIconsLoaded++;
          if (numIconsLoaded === numIconsToLoad) addLayer(mapRef);
        }
      );

      mapRef.current.addSource('points', {
        type: 'geojson',
        data: getGeoJSONData()
      });
    });

    return () => mapRef.current.remove();
  }, []); // Empty dependency array to run only once

  return <div ref={mapContainerRef} style={{ height: '100%' }}></div>;
};

function addLayer(mapRef) {
  // Add a layer to show an icon on every point.
  mapRef.current.addLayer({
    id: 'points',
    type: 'symbol',
    source: 'points',
    // Define layout and paint properties for the default appearance of symbols in this layer
    layout: {
      'icon-allow-overlap': true,
      'icon-image': 'hotel',
      'icon-size': 0.75,
      'text-field': ['get', 'name'],
      'text-font': ['DIN Pro Medium', 'Arial Unicode MS Regular'],
      'text-size': 12,
      'text-offset': [0, 1.2],
      'text-anchor': 'top',
      'text-allow-overlap': true
    },
    paint: {
      'text-color': '#333333',
      'text-halo-color': '#ffffff',
      'text-halo-width': 1,
      'icon-translate': [0, 0],
      'text-translate': [0, 0]
    },
    appearances: [
      {
        name: 'clicked',
        condition: ['boolean', ['feature-state', 'currentlySelected'], false],
        properties: {
          // These properties will be used when the currentlySelected feature state is active
          'icon-image': 'hotel-active',
          'icon-translate': [0, -12],
          'text-translate': [0, -12],
          'text-color': '#4264fb',
          'text-halo-color': '#c0caff',
          'text-halo-width': 2
        }
      },
      {
        name: 'hovered',
        condition: ['boolean', ['feature-state', 'hover'], false],
        properties: {
          // These properties will be used when the hover feature state is active and currentlySelected is not
          'icon-image': 'hotel-hover',
          'icon-translate': [0, -8],
          'text-translate': [0, -8],
          'text-color': '#d06000'
        }
      },
      {
        name: 'has-been-clicked',
        condition: ['boolean', ['feature-state', 'hasBeenClicked'], false],
        properties: {
          // These properties will be used then the hasBeenClicked feature state is active and neither hover nor currentlySelected are
          'icon-image': 'hotel-clicked',
          'icon-opacity': 0.45,
          'text-opacity': 0.45
        }
      }
    ]
  });

  // Store the currently selected feature and the features that have been
  // selected some time
  let selectedFeature = null;
  const clickedFeatures = [];

  // When the mouse hovers over the feature we set the hover feature state to true
  // and change the pointer
  mapRef.current.addInteraction('hover-in', {
    type: 'mouseenter',
    target: { layerId: 'points' },
    handler: (e) => {
      mapRef.current.setFeatureState(e.feature, { hover: true });
      mapRef.current.getCanvas().style.cursor = 'pointer';
    }
  });

  // When the mouse hovers outside the feature we set the hover feature state to false
  // and change the pointer
  mapRef.current.addInteraction('hover-out', {
    type: 'mouseleave',
    target: { layerId: 'points' },
    handler: (e) => {
      mapRef.current.setFeatureState(e.feature, { hover: false });
      mapRef.current.getCanvas().style.cursor = '';
    }
  });

  // When the mouse is clicked on a feature we set the currentlySelected feature state to true,
  // unselect the previous select one if any and store this feature both as the selected feature
  // and in the list of features that have been selected
  mapRef.current.addInteraction('click', {
    type: 'click',
    target: { layerId: 'points' },
    handler: (e) => {
      // If we click on a feature and there was some of it selected, we first
      // deselect that one
      if (selectedFeature) {
        mapRef.current.setFeatureState(selectedFeature, {
          currentlySelected: false
        });
      }
      // We store this feature as the currently selected feature and in the list
      // of feature that have been selected
      selectedFeature = e.feature;
      clickedFeatures.push(e.feature);
      mapRef.current.setFeatureState(e.feature, {
        currentlySelected: true,
        hasBeenClicked: true
      });
    }
  });

  // When the mouse is clicked outside of any feature, we unselect the currently selected feature if
  // there's any or remove all features from the list of feature that have been selected to get back
  // to the initial state
  mapRef.current.addInteraction('map-click', {
    type: 'click',
    handler: () => {
      // When we click on the map we unselect the currently selected feature
      // If there was none selected we reset the state of all features to the default one
      if (selectedFeature) {
        mapRef.current.setFeatureState(selectedFeature, {
          currentlySelected: false
        });
        selectedFeature = null;
      } else {
        clickedFeatures.forEach((f) => {
          mapRef.current.setFeatureState(f, { hasBeenClicked: false });
        });
        clickedFeatures.length = 0;
      }
    }
  });
}

function getGeoJSONData() {
  return {
    type: 'FeatureCollection',
    features: [
      {
        type: 'Feature',
        id: 1,
        properties: {
          name: 'Hotel Berguedà'
        },
        geometry: {
          coordinates: [1.8452993238082342, 42.100164223399275],
          type: 'Point'
        }
      },
      {
        type: 'Feature',
        id: 2,
        properties: {
          name: 'Hotel Andorra'
        },
        geometry: {
          coordinates: [1.8438590191857145, 42.1004178052402],
          type: 'Point'
        }
      },
      {
        type: 'Feature',
        id: 3,
        properties: {
          name: 'Hotel Catalunya'
        },
        geometry: {
          coordinates: [1.844225198327564, 42.10130533369667],
          type: 'Point'
        }
      },
      {
        type: 'Feature',
        id: 4,
        properties: {
          name: 'Hotel Cervol'
        },
        geometry: {
          coordinates: [1.8443594640122, 42.0990955459275],
          type: 'Point'
        }
      },
      {
        type: 'Feature',
        id: 5,
        properties: {
          name: 'Hotel Estel'
        },
        geometry: {
          coordinates: [1.8449697625811154, 42.09869705141318],
          type: 'Point'
        }
      },
      {
        type: 'Feature',
        id: 6,
        properties: {
          name: 'Hotel Europa'
        },
        geometry: {
          coordinates: [1.8471058075726603, 42.09978384873651],
          type: 'Point'
        }
      },
      {
        type: 'Feature',
        id: 7,
        properties: {
          name: 'Hotel Queralt'
        },
        geometry: {
          coordinates: [1.8455739474818813, 42.10182152060625],
          type: 'Point'
        }
      },
      {
        type: 'Feature',
        id: 8,
        properties: {
          name: 'Hotel Núria'
        },
        geometry: {
          coordinates: [1.8427787800360136, 42.10039061289771],
          type: 'Point'
        }
      },
      {
        type: 'Feature',
        id: 9,
        properties: {
          name: 'Hotel Patum'
        },
        geometry: {
          coordinates: [1.8433280487479635, 42.0994396753579],
          type: 'Point'
        }
      }
    ]
  };
}

export default MapboxExample;
```
