![](https://user-images.githubusercontent.com/14943122/138544497-bb432714-c2af-43d7-bd56-29c6362e5448.png)

[NavigationContainer](https://reactnavigation.org/docs/navigation-container/)
とりあえず、全体に関わることを設定してるコンポーネントくさい。

```typescript
export default function Navigation({ colorScheme }: { colorScheme: ColorSchemeName }) {
  return (
    <NavigationContainer
      linking={LinkingConfiguration}
      theme={colorScheme === 'dark' ? DarkTheme : DefaultTheme}>
      <RootNavigator />
    </NavigationContainer>
  );
}
```

----

RootNavigatorは下記。

```typescript
function RootNavigator() {
  return (
    <Stack.Navigator>
      <Stack.Screen name="Root" component={BottomTabNavigator} options={{ headerShown: false }} />
      <Stack.Screen name="NotFound" component={NotFoundScreen} options={{ title: 'Oops!' }} />
      <Stack.Group screenOptions={{ presentation: 'modal' }}>
        <Stack.Screen name="Modal" component={ModalScreen} />
      </Stack.Group>
    </Stack.Navigator>
  );
}
```

