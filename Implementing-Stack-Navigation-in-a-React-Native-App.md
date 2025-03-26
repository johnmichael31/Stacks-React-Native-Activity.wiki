
### **Activity: Implementing Stack Navigation in a React Native App**  
**Objective:**  
Students will set up a React Native (Expo) project and implement stack navigation using `@react-navigation/native-stack`. They will create two screens and navigate between them.  

**Instructions:**  

#### **Part 1: Project Setup**  
1. Open a terminal and create a new React Native project using Expo:  
   ```
   npx create-expo-app MyStackApp
   cd MyStackApp
   ```
2. Install React Navigation:  
   ```
   npm install @react-navigation/native
   ```
3. Install required dependencies:  
   ```
   npx expo install react-native-screens react-native-safe-area-context react-native-gesture-handler react-native-reanimated react-native-vector-icons @react-native-masked-view/masked-view
   ```
4. Install the stack navigator:  
   ```
   npm install @react-navigation/native-stack
   ```

---

#### **Part 2: Implement Stack Navigation**  
1. Open `App.js` and modify it as follows:  
   ```jsx
   import React from 'react';
   import { NavigationContainer } from '@react-navigation/native';
   import { createNativeStackNavigator } from '@react-navigation/native-stack';
   import HomeScreen from './screens/HomeScreen';
   import DetailsScreen from './screens/DetailsScreen';

   const Stack = createNativeStackNavigator();

   export default function App() {
     return (
       <NavigationContainer>
         <Stack.Navigator>
           <Stack.Screen name="Home" component={HomeScreen} />
           <Stack.Screen name="Details" component={DetailsScreen} />
         </Stack.Navigator>
       </NavigationContainer>
     );
   }
   ```
2. Inside the `screens` folder, create two files: `HomeScreen.js` and `DetailsScreen.js`.

---

#### **Part 3: Create Screens**  
**📌 HomeScreen.js**  
```jsx
import React from 'react';
import { View, Text, Button } from 'react-native';

const HomeScreen = ({ navigation }) => {
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <Text>Home Screen</Text>
      {/* TODO: Customize this screen with your own content */}
      <Button title="Go to Details" onPress={() => navigation.navigate('Details')} />
    </View>
  );
};

export default HomeScreen;


```

**📌 DetailsScreen.js**  
```jsx
import React from 'react';
import { View, Text } from 'react-native';

const DetailsScreen = () => {
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <Text>Details Screen</Text>
      {/* TODO: Modify this screen with your own design and content */}
    </View>
  );
};

export default DetailsScreen;

---

#### **Part 4: Run and Test the App**  
1. Start the development server using:  
   ```
   npx expo start
   ```




