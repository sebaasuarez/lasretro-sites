# Las Retro Linktree Measurement Flow

Landing: `https://links.lasretro.com/`
GTM container: `GTM-WSBKWMHF`

## DataLayer Events

### Linktree Page View

Event name:

```text
lasretro_linktree_view
```

Parameters:

```text
measurement_area = linktree
content_group = linktree
page_path = /
page_type = linktree
page_location = https://links.lasretro.com/
page_title = Las Retro | Camisetas retro de futbol
brand = Las Retro
```

### Link Click

Event name:

```text
lasretro_link_click
```

Parameters:

```text
measurement_area = linktree
content_group = linktree
page_path = /
link_name = sitio_web | whatsapp | instagram | dosnodos
link_label = Sitio web | WhatsApp | Instagram | Dos Nodos
link_position = 1 | 2 | 3 | 4
link_url = destination URL
outbound_destination = sitio_web | whatsapp | instagram | dosnodos
page_type = linktree
brand = Las Retro
```

## GTM Setup

Create these Data Layer Variables:

```text
measurement_area
content_group
page_path
page_type
page_location
page_title
brand
link_name
link_label
link_position
link_url
outbound_destination
```

Create these Custom Event triggers:

```text
Custom Event: lasretro_linktree_view
Custom Event: lasretro_link_click
```

Create these GA4 Event tags:

```text
GA4 Event: linktree_view
Trigger: lasretro_linktree_view
Parameters: all page/linktree parameters above
```

```text
GA4 Event: linktree_click
Trigger: lasretro_link_click
Parameters: all click parameters above
```

## GA4 Reporting

Use `measurement_area = linktree` or `content_group = linktree` to separate the linktree from the main website.

Recommended GA4 custom dimensions:

```text
measurement_area
content_group
page_type
link_name
link_label
outbound_destination
```
