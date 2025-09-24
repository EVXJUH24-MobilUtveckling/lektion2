---
author: Lektion 2
date: MMMM dd, YYYY
paging: "%d / %d"
---

# Lektion 2

## Agenda

1. Frågor och repetition
2. Styling och responsiv design i React Native
3. Gruppövning
4. Quiz frågor
5. Övning med handledning

---

# Repetition: React Native Grunderna

- React Native = React för mobilutveckling
- En kodbas →  flera plattformar (iOS/Android)
- Expo för snabb utveckling och testning
- Flexbox som primär layout-teknik
- Styling med StyleSheet.create() och inline-styles

---

# Skillnader mellan Webb och Mobil Design

## Webb vs Mobil

- **Skärmstorlek**: Desktop ~1920px vs Mobil ~375px
- **Interaktion**: Mus + tangentbord vs Touch + gester
- **Orientering**: Mestadels landscape vs portrait/landscape
- **Prestanda**: Kraftfull CPU vs begränsad batteritid
- **Kontext**: Stillasittande vs rörelse och distraktioner

---

# Mobile First Design Thinking

## Varför Mobile First?

- Majoriteten av användare är på mobil
- Begränsningar tvingar fram bättre prioritering
- Enklare att skala upp än ner
- Bättre prestanda som standard

## Mobile First Process

1. Designa för minsta skärmen först
2. Fokusera på kärnfunktionalitet
3. Skala upp successivt
4. Lägg till funktioner för större skärmar

---

# React Native Layout Basics

## Komponenter

```jsx
import { View, Text, ScrollView, SafeAreaView } from 'react-native';

// View = <div> på webben
// Text = <p>, <h1>, <span> på webben
// ScrollView = scrollbar container
// SafeAreaView = undviker notch/status bar
```

## Flexbox som standard

```jsx
<View style={{
  flex: 1,              // Ta upp tillgängligt utrymme
  flexDirection: 'column', // 'row' eller 'column'
  justifyContent: 'center', // main axis
  alignItems: 'center'      // cross axis
}}>
```

---

# Responsiv Design i React Native

## Dimensions API

```jsx
import { Dimensions } from 'react-native';

const { width, height } = Dimensions.get('window');
const screenData = Dimensions.get('screen');

// Använd för att anpassa layout
const isTablet = width > 768;
const isLandscape = width > height;
```

## Percentage-baserade Storlekar

```jsx
const styles = StyleSheet.create({
  container: {
    flex: 1,                // Hela bredden
    width: '100%',          // Hela bredden
    height: '50%',          // Halva höjden
    paddingHorizontal: '5%' // 5% padding på sidorna
  }
});
```

---

# Avancerad responsiv design

## useDeviceOrientation Hook
```jsx
import { useDeviceOrientation } from '@react-native-community/hooks';

function MyComponent() {
  const orientation = useDeviceOrientation();
  
  return (
    <View style={{
      flexDirection: orientation.portrait ? 'column' : 'row'
    }}>
      {/* Content adapts to orientation */}
    </View>
  );
}
```

## Conditional Styling
```jsx
const styles = StyleSheet.create({
  container: {
    padding: isTablet ? 20 : 10,
    fontSize: width < 400 ? 14 : 16
  }
});
```

---

# Styling i React Native

## StyleSheet vs Inline Styles

```jsx
// Inline (för dynamiska styles)
<View style={{ backgroundColor: isActive ? 'blue' : 'gray' }} />

// StyleSheet (bättre prestanda)
const styles = StyleSheet.create({
  container: {
    backgroundColor: 'blue',
    padding: 20
  }
});

<View style={styles.container} />
```

## Kombinera Styles

```jsx
// Kombinera flera styles
<View style={[styles.container, styles.highlighted]} />

// Conditional styling
<View style={[
  styles.container, 
  isActive && styles.active
]} />
```

---

# Färger och Teman

## Färgsystem

```jsx
const colors = {
  primary: '#007AFF',
  secondary: '#FF9500',
  success: '#34C759',
  danger: '#FF3B30',
  
  white: '#FFFFFF',
  light: '#F2F2F7',
  medium: '#8E8E93',
  dark: '#1C1C1E',
  black: '#000000'
};
```

## Dark Mode Support
```jsx
function ThemedComponent() {
  const colorScheme = useColorScheme();
  
  const backgroundColor = colorScheme === 'dark' 
    ? colors.dark 
    : colors.white;
    
  return <View style={{ backgroundColor }} />;
}
```

---

# Typography och Text Styling

## Text Hierarki

```jsx
const textStyles = StyleSheet.create({
  heading: {
    fontSize: 22,
    fontWeight: '600',
    lineHeight: 28
  },
  body: {
    fontSize: 16,
    lineHeight: 24
  },
});

// Custom fonts: I app.json
"expo": {
  "fonts": ["./assets/fonts/CustomFont.ttf"]
}

// I style
text: {
  fontFamily: 'CustomFont',
  fontSize: 16
}
```

---

# Layout mönster: Card Layout

```jsx
const Card = ({ children }) => (
  <View style={styles.card}>
    {children}
  </View>
);

const styles = StyleSheet.create({
  card: {
    backgroundColor: 'white',
    borderRadius: 12,
    padding: 16,
    margin: 8,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 8,
    elevation: 3 // Android shadow
  }
});
```

---

# Layout mönster: List Layout

```jsx
import { FlatList } from 'react-native';

<FlatList
  data={items}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => <ListItem item={item} />}
  contentContainerStyle={{ padding: 16 }}
  showsVerticalScrollIndicator={false}
/>
```

---

# UX Principer för Mobil

## Touch Targets

- Minimum 44px × 44px (iOS guidelines)
- Minimum 48dp × 48dp (Android Material Design)
- Lämna mellanrum mellan klickbara element
- Gör viktiga knappar större

```jsx
const styles = StyleSheet.create({
  button: {
    minHeight: 44,
    minWidth: 44,
    padding: 12,
    margin: 8
  }
});
```

## Thumb Zone Design

- Placera viktiga funktioner inom räckhåll för tummen
- Undre delen av skärmen = lättast att nå
- Övre hörnen = svårast att nå

---

# Navigation och Information Architecture

## Shallow Navigation

- Maximalt 3-4 nivåer djup
- Använd tabs för huvudsektioner
- Stack navigation för detaljer

## Clear Visual Hierarchy

```jsx
const styles = StyleSheet.create({
  primaryButton: {
    backgroundColor: colors.primary,
    color: 'white',
    fontSize: 16,
    fontWeight: 'bold'
  },
  secondaryButton: {
    backgroundColor: 'transparent',
    borderColor: colors.primary,
    borderWidth: 1,
    color: colors.primary
  }
});
```

---

# Performance och Optimering

## Image Optimization

```jsx
import { Image } from 'react-native';

<Image
  source={{ uri: 'https://example.com/image.jpg' }}
  style={{ width: 200, height: 200 }}
  resizeMode="cover"          // Viktigt för prestanda
  defaultSource={placeholder} // Placeholder medan loading
/>
```

## Lazy Loading Lists

```jsx
<FlatList
  data={largeDataSet}
  renderItem={renderItem}
  getItemLayout={(data, index) => ({
    length: ITEM_HEIGHT,
    offset: ITEM_HEIGHT * index,
    index
  })}
  removeClippedSubviews={true}
  maxToRenderPerBatch={10}
/>
```

---

# Accessibility (A11y)

## Grundläggande Accessibility

```jsx
<TouchableOpacity
  accessible={true}
  accessibilityLabel="Skicka meddelande"
  accessibilityHint="Dubbelklicka för att skicka ditt meddelande"
  accessibilityRole="button"
>
  <Text>Skicka</Text>
</TouchableOpacity>
```

## Text Scaling

```jsx
import { PixelRatio } from 'react-native';

const fontSize = {
  small: 14 * PixelRatio.getFontScale(),
  medium: 16 * PixelRatio.getFontScale(),
  large: 18 * PixelRatio.getFontScale()
};
```

---

# Praktiska Design Tips: Spacing System

```jsx
const spacing = {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,
  xl: 32,
  xxl: 48
};

// Använd konsekvent i hela appen
margin: spacing.md,
padding: spacing.sm
```

---

# Praktiska Design Tips: Design Tokens

```jsx
export const theme = {
  colors,
  spacing,
  borderRadius: {
    small: 4,
    medium: 8,
    large: 12
  },
  shadows: {
    small: {
      shadowColor: '#000',
      shadowOffset: { width: 0, height: 1 },
      shadowOpacity: 0.1,
      shadowRadius: 2,
      elevation: 1
    }
  }
};
```

---

# Vanliga Designmisstag att Undvika

## Undvik

- För små touch targets (< 44px)
- Överanvändning av färger
- Inkonsekvent spacing
- Text som inte skalar
- Ignorera plattformsspecifika guidelines

## Rekommenderas

- Konsekvent design system
- Plattformsspecifik känsla (iOS vs Android)
- Testa på riktiga enheter
- Använd native komponenter när möjligt
- Fokusera på core functionality först

---

# Design System Exempel

```jsx
// theme.js
export const theme = {
  colors: {
    primary: '#007AFF',
    secondary: '#FF9500',
    background: '#F2F2F7',
    surface: '#FFFFFF',
    text: '#000000',
    textSecondary: '#8E8E93'
  },
  typography: {
    h1: { fontSize: 28, fontWeight: 'bold' },
    h2: { fontSize: 22, fontWeight: '600' },
    body: { fontSize: 16, lineHeight: 24 },
    caption: { fontSize: 12, color: '#8E8E93' }
  },
  spacing: [0, 4, 8, 16, 24, 32, 48],
  borderRadius: [0, 4, 8, 12, 16]
};
```

---

# Gruppövning: Recept App

Bygg en startsida för en modern receptapp för matlagning där användare kan upptäcka och spara favoritrecept.

## Krav för Startsidan

### Element

Följande element skall finnas på startsidan:

- **App-logotype** med namnet "RecipeApp"
- **Sökfält** för att söka recept
- **Användarprofil-ikon**
- **Kategori-sektion** med 6 matkategorier (ex: Frukost, Lunch, Middag, Vegetariskt, Desserter, Snacks)
- **"Dagens recept"** - ett featured recept med stor bild
- **"Populära recept"** - lista med 5 populära recept
- **Navigation bar** med 4 tabs (Home, Favoriter, Lägg till, Profil)

### Innehållsdata

Använd denna exempeldata (eller hitta på egen):

**Dagens recept:**
- Titel: "Krämig Laxpasta"
- Tid: "25 min"
- Svårighet: "Medel" 
- Betyg: 4.8/5

**Populära recept:**
1. "Pannkakor" - 15 min - 4.9/5
2. "Caesar Sallad" - 10 min - 4.7/5  
3. "Kött-och Potatisgratäng" - 60 min - 4.6/5
4. "Smoothie Bowl" - 5 min - 4.8/5
5. "Fish & Chips" - 45 min - 4.5/5

## Design-utmaningar

Ni måste självständigt besluta:

- **Layout och placering** av alla element
- **Färgschema** för hela appen
- **Typografi** och text-hierarki
- **Spacing och proportioner**
- **Hur kategorierna presenteras** (rutnät, horisontell scroll, etc.)
- **Hur receptlistan visas** (cards, list items, etc.)
- **Storlekar på bilder** och touch targets

## Redovisning

Vi samlas efteråt och ni får redovisa era appar.

Motivera alla designval!

---

# Quiz Frågor

1. Vad innebär "Mobile First" design?
2. Vilken är minsta rekommenderade storlek för touch targets?
3. Vad är skillnaden mellan StyleSheet och inline styles?
4. Hur implementerar man responsiv design i React Native?
5. Vilka är de viktigaste UX-principerna för mobil?
6. Vad är Design Tokens och varför använder man dem?
7. Hur optimerar man prestanda för stora listor?

---

# Quiz Svar

1. Designa för mobilskärmar först, sedan skala upp till större skärmar
2. Minimum 44px × 44px (iOS) eller 48dp × 48dp (Android)
3. StyleSheet ger bättre prestanda, inline styles bra för dynamiska värden
4. Med Dimensions API, percentage-based sizing och conditional styling
5. Stora touch targets, thumb-zone design, shallow navigation, clear hierarchy
6. Fördefinierade designvärden som säkerställer konsistens
7. Med FlatList, getItemLayout, lazy loading och begränsat renderItem antal
