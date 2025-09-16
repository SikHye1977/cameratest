# 카메라 테스트 데모

## 사전 세팅 및 버전

리액트 네이티브 0.72.9 버전 사용
cocoapods, activesupport 버전 조정

```
gem 'cocoapods', '1.12.1'
gem 'activesupport', '~> 7.0', '<= 7.0.8'
```

pod file에서 Flipper 미사용하게 설정 변경

## 카메라 라이브러리

react-native-camera 사용
(react-native-vision-camera는 오류가 너무 많아서 사용 안함)
deprecated된 라이브러리라 향후 문제 발생 가능성 있음

node_modules/react-native-camera/src/RNCamera.js 파일에서 ViewPropTypes만 새로 import (deprecated 된 Props여서)

```
import { ViewPropTypes } from 'deprecated-react-native-prop-types';
```

실제 기기 작동 테스트 성공

## 바코드(QR) 리더추가

```
const handleBarCodeRead = ({data, type}: {data: string; type: string}) => {
    if (!scanned) {
      setScanned(true);
      console.log(`QR/Barcode (${type}):`, data);
      Alert.alert('QR 코드 인식됨', data, [
        {
          text: '다시 스캔',
          onPress: () => setScanned(false),
        },
      ]);
    }
  };
```
