Each Mapseed flavor contains a `config.yml` file that is used to configure application behavior. There are many config options, and this section of the wiki is intended to be a (work in progress) catalog of those options and how to use them.

### Story mode configuration
The `story` section of the `config.yml` file configures the behavior of a flavor's story mode. You can control which points on your map appear in a story, the zoom and pan of the map for individual story points, whether the spotlight overlay appears, etc.

Here is an example of a full story configuration with all options in use:

```
story:
  budget-priorities:
    tagline: _(Next budget priority)
    default_zoom: 17
    default_basemap: satellite
    default_visible_layers:
      - 2015-budget-priorities
      - city-council-districts
    order: 
      - url: street-paving
        spotlight: false
      - url: report/214
        zoom: 10
        panTo:
          lat: -122.24877834320068
          lng: 47.731328313742345
      - url: kenmore-channel
        spotlight: false
      - url: park-improvements
        spotlight: false
        sidebar_icon_url: /static/css/images/markers/map-pin-marker.png

```