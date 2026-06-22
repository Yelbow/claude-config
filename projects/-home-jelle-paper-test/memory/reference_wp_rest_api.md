---
name: reference_wp_rest_api
description: "Wat wel en niet werkt via de WordPress REST API — geleerd bij bouwen NGtalen.nl (juni 2026). Auth, plugins, patterns, templates, CSS, Fluent Forms, gotchas."
metadata: 
  node_type: memory
  type: reference
  originSessionId: 4067f4ec-6d1b-4d15-8ce3-e7c1c49fc05f
---

## Auth
Altijd `requests` met `auth=(user, app_password)`. App password aanmaken via WP Admin > Users > Application Passwords.
```python
auth = ('Jelle', 'zlxy g5Fi hEUu yDJn J7Vr P5JA')
```

---

## ✅ Wat WEL werkt

### Plugins installeren & activeren
```python
requests.post('https://site.nl/wp-json/wp/v2/plugins', auth=auth,
    json={'slug': 'ultimate-addons-for-gutenberg', 'status': 'active'})
```
Geeft `{"name": "...", "status": "active"}` terug. Werkt voor elke plugin op wordpress.org.

### Actief theme ophalen
```python
requests.get('https://site.nl/wp-json/wp/v2/themes?status=active', auth=auth)
# → d[0]['stylesheet'] geeft slug, bijv. 'ollie'
```

### Synced patterns (wp_block) aanmaken/bijwerken
```python
# Aanmaken
requests.post('https://site.nl/wp-json/wp/v2/blocks', auth=auth,
    json={'title': 'Naam', 'content': '<!-- wp:group ... -->', 'status': 'publish'})
# → geeft numeric ID terug, gebruik die voor referentie in pagina's

# Bijwerken
requests.post('https://site.nl/wp-json/wp/v2/blocks/{id}', auth=auth,
    json={'content': nieuwe_content})

# Synced pattern invoegen in pagina-content:
'<!-- wp:block {"ref": 25} /-->'
```

### templateLock: contentOnly op synced patterns
Voeg `"templateLock":"contentOnly"` toe aan de outer `wp:group` attributes.
Dan is tekst/afbeelding overschrijfbaar per pagina maar structuur vergrendeld.
```python
import json, re
def add_content_only(content):
    def inject(m):
        attrs = json.loads(m.group(1))
        attrs['templateLock'] = 'contentOnly'
        return f'<!-- wp:group {json.dumps(attrs)}'
    return re.sub(r'<!-- wp:group ({.*?})', inject, content, count=1)
```

### Pagina's aanmaken/bijwerken
```python
requests.post('https://site.nl/wp-json/wp/v2/pages', auth=auth,
    json={'title': 'Titel', 'content': block_html, 'status': 'draft', 'slug': 'slug'})
requests.post('https://site.nl/wp-json/wp/v2/pages/{id}', auth=auth,
    json={'content': nieuwe_content})
```

### Pagina-content ophalen (RAW block markup)
**KRITIEK:** Altijd `?context=edit` meegeven. Zonder dit is `content.raw` leeg.
```python
r = requests.get('https://site.nl/wp-json/wp/v2/pages/{id}?context=edit', auth=auth)
raw = r.json()['content']['raw']  # bevat <!-- wp:... --> block markup
```

### FSE Template Parts aanmaken/bijwerken
Template part slugs hebben het formaat `theme//{slug}` (bijv. `ollie//header`).
```python
# Aanmaken
requests.post('https://site.nl/wp-json/wp/v2/template-parts', auth=auth,
    json={'slug': 'header', 'title': 'Header', 'content': block_html,
          'status': 'publish', 'area': 'header'})  # area: header | footer | uncategorized

# Bijwerken (let op: gebruik theme//slug als ID)
requests.post('https://site.nl/wp-json/wp/v2/template-parts/ollie//header', auth=auth,
    json={'content': nieuwe_content})

# Ophalen (ook hier ?context=edit nodig voor raw)
requests.get('https://site.nl/wp-json/wp/v2/template-parts/ollie//header?context=edit', auth=auth)
```

### FSE Page Template bijwerken (bijv. om CSS in te injecteren)
```python
r = requests.get('https://site.nl/wp-json/wp/v2/templates/ollie//page', auth=auth)
content = r.json()['content']['raw']
new = '<!-- wp:template-part {"slug":"ngtalen-custom-css","theme":"ollie"} /-->\n' + content
requests.post('https://site.nl/wp-json/wp/v2/templates/ollie//page', auth=auth,
    json={'content': new})
```

### CSS injecteren (workaround — zie ook ❌ Global Styles)
Maak een template part aan met een `wp:html` block dat een `<style>` tag bevat.
Voeg die template part toe bovenaan het page template. Browsers verwerken `<style>` in de body.
```python
css_block = '<!-- wp:html -->\n<style id="custom-css">\n.u-hero-height{...}\n</style>\n<!-- /wp:html -->'
requests.post('https://site.nl/wp-json/wp/v2/template-parts', auth=auth,
    json={'slug': 'custom-css', 'title': 'Custom CSS', 'content': css_block,
          'status': 'publish', 'area': 'uncategorized'})
```

### Fluent Forms — formulier aanmaken
```python
requests.post('https://site.nl/wp-json/fluentform/v1/forms', auth=auth,
    json={'title': 'Contactformulier', 'form_fields': json.dumps(fields_dict)})
# → geeft {'formId': 3, 'message': '...'} terug
# Formulier invoegen in pagina via shortcode: [fluentform id="3"]
```

### Fluent Forms — formulieren ophalen
```python
requests.get('https://site.nl/wp-json/fluentform/v1/forms', auth=auth)
```

---

## ❌ Wat NIET werkt / beperkingen

### Global Styles CSS via REST
- `GET /wp-json/wp/v2/global-styles/themes/ollie` → werkt (leest theme defaults)
- `POST /wp-json/wp/v2/global-styles/themes/ollie` → **404** (route bestaat niet)
- `PUT` → **404**
- `POST /wp-json/wp/v2/global-styles/{numeric_id}` → werkt WEL, maar alleen als er al een user customization post bestaat
- Die post wordt pas aangemaakt als de gebruiker één keer iets opslaat in de Site Editor (Appearance > Editor > Stijlen)
- Oplossing: CSS via template part workaround (zie hierboven), of gebruiker opent Site Editor eenmalig

### Global Styles kleurpalet (theme.json palette)
- Niet instelbaar via REST zonder de numeric global styles post ID
- Kleuren wel declareren via CSS custom properties (`:root { --kleur: #F14000; }`)
- Workaround: gebruiker stelt kleuren in via Site Editor > Stijlen > Kleuren

### Fluent Forms e-mailnotificaties
- `POST /wp-json/fluentform/v1/forms/{id}/notifications` → **404**
- Notificaties moeten handmatig ingesteld worden in WP Admin > Fluent Forms > formulier > Settings > Email Notifications

### Settings endpoint — geen CSS veld
- `/wp-json/wp/v2/settings` bevat geen `additional_css` of `custom_css` veld
- Customizer additional_css is niet beschikbaar via REST

### Themes installeren via REST
- Werkt niet zoals plugins (geen `POST /wp-json/wp/v2/themes` met slug)
- Themes moeten handmatig of via WP-CLI geïnstalleerd worden

---

## Handige patronen

### Bulk kleurvervanging in block content
```python
def fix_colors(content):
    return (content
        .replace('#e85e1e', '#F14000')
        .replace('#c94e10', '#D93800')
        .replace('#f9f6f2', '#F8F8F8'))
```

### CSS gradient op knoppen via selector (Gutenberg ondersteunt geen gradient op buttons natively)
```css
.wp-block-button__link[style*="#F14000"] {
  background: linear-gradient(to right, #F14000, #FA8203) !important;
}
```

### Synced pattern referentie in pagina-content
```
<!-- wp:block {"ref": 25} /-->
```

### Template part referentie in template/pagina-content
```
<!-- wp:template-part {"slug":"header","theme":"ollie"} /-->
```

### Alle routes verkennen
```python
r = requests.get('https://site.nl/wp-json/wp/v2', auth=auth)
routes = r.json()['routes']
for route in routes:
    if 'global' in route or 'template' in route:
        print(route)
```
