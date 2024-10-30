# 스타일 가이드

## 색상 시스템
```javascript
const colors = {
primary: '#1a73e8', // 주요 버튼, 링크
secondary: '#5f6368', // 보조 텍스트
background: '#ffffff', // 배경
text: '#202124', // 기본 텍스트
error: '#d93025', // 에러 메시지
success: '#1e8e3e' // 성공 메시지
};
```

## Styled Components 예시

### 버튼 스타일
```javascript
const Button = styled.button background: ${props => props.primary ? colors.primary : 'white'}; color: ${props => props.primary ? 'white' : colors.primary}; padding: 10px 20px; border-radius: 4px; border: 1px solid ${colors.primary};
```

## 공통 스타일
- 폰트: Noto Sans KR
- 기본 여백: 8px 단위 사용