# Objective-C Waymark SDK  

## Описание

Эта страница содержит формальное описание API для WaymarkSDK.
Список доступных классов и методов, которые предоставляют следующий функционал:
 * автоматическая регистрация Вашего iPhone на Waymark Platform;
 * автоматическая авторизация на Waymark Platform;
 * взаимодействие с iBeacon сигналами и получение информации с сервера;
 * отправка информации о показанном локальном push-уведомлении
 * получение серверных push-уведомлений

API представленные дальше могут быть использованы чтобы создать 
полноценное iOS приложение используя WaymarkSDK и Waymark Platform

## Использование

### Инициализания

Чтобы использовать WaymarkSDK Вы должны получить уникальный **apiKey**. Чтобы его получить, пожалуйста, обратитесь в службу поддержки Waymark.

Прежде всего Вы должны определить объект WaymarkSDK и  WaymarkSDKDelegate протокол:

```Objective-C
#import "WaymarkSDK.h"

@interface MyCustomViewController : ViewController <WaymarkSDKDelegate>
@property (strong, nonatomic) WaymarkSDK *waymark;
@end

```

Инициализируйте WaymarkSDK объект с полученным **apiKey**. Установите delegate.

```Objective-C
// kWMAPIKey - your apiKey
_waymark = [[WaymarkSDK alloc] initWithApiKey:kWMAPIKey];
_waymark.delegate = self;
```

### Start/Stop SDK

Чтобы запустить или остановить WaymarkSDK надо вызвать следующие методы:

```Objective-C
[_waymark start];
// or
[_waymark stop];
```

### Server Push

Для того, чтобы использовать возможность получать серверные push-уведомления от Waymark Platform необходимо получить **APN сертификат** на сайте developer.apple.com в своем [личном кабинете](https://developer.apple.com/account/ios/certificate/?teamId=9L9SSEDTLA) и отправить его в службу поддержки Waymark. 
В `Capabilities` Вашего прииложения включить Push Notification.

В `AppDelegate` Вашего приложения в методе `application: didFinishLaunchingWithOptions:` надо выполнить `[[UIApplication sharedApplication] registerForRemoteNotifications]`, чтобы приложение принимало уведомления с сервера.

Следующий шаг: получение **deviceToken**. Для этого надо использовать методы `application: didRegisterForRemoteNotificationsWithDeviceToken` и `application: didFailToRegisterForRemoteNotificationsWithError` в Вашем AppDelegate.m.

При успешном получении **deviceToken** его надо зарегестрировать на платформе Waymark. Для этого необходимо вызвать метод `registerDeviceToken:`

```Objective-C
// system push notification registration success callback
- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {
      [_waymark registerDeviceToken:deviceToken];
}

// system push notification registration error callback
- (void)application:(UIApplication *)application didFailToRegisterForRemoteNotificationsWithError:(NSError *)error {
    NSLog(@"Failed to get token, error: %@", error);
}
```

Для того, чтобы получить и обработать push-уведомление с сервера необходимо использовать метод `application:didReceiveRemoteNotification:` в Вашем AppDelegate.m.

```Objective-C
- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo {
  NSLog(@"NavApplication recieved remote notification: %@",userInfo);
}
```

### WMPush Class

```Objective-C
@interface WMPush : NSObject
@property (nonatomic, strong) NSString *title;
@property (nonatomic, strong) NSString *text;
@property (nonatomic, strong) NSString *type;
@property (nonatomic, strong) NSString *targetting;
@property (nonatomic, strong) NSString *key;
@end
```

### Delegate

Чтобы получить и обработать локальные psuh-уведомления необходимо использовать метод `waymarkSDK: recievedPush:` протокола WaymarkSDKDelegate.

```Objective-C
- (void) waymarkSDK:(WaymarkSDK *)waymarkSDK recievedPush:(WMPush *)push{
// handle push
}
```

В методе `waymarkSDK:authentificationFailedWithError:` протокола WaymarkSDKDelegate вы можете получать и обрабатывать информацию об ошибках, если они появляются при работе приложения.

```Objective-C
- (void) waymarkSDK:(WaymarkSDK *)waymarkSDK authentificationFailedWithError:(NSError *)error{
  NSLog(@"%@",error);
}
```