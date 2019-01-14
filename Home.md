### 목차

- [AppDelegate](#appdelegate)
- [Closure](#Closure)
- [UICollectionView](#UIcollectionview)
- [UIButton-addTarget](#UIButton-addTarget)
- [AVPlayer](#AVPlayer)
  - [UISlider](###UISlider)



------





# AppDelegate



# Closure



# UICollectionView

Document : https://developer.apple.com/documentation/uikit/uicollectionview





------



# UIButton-addTarget

`UIView` 안에 있는 `UIButton`을 만들자

그리고 UIButton을 처리할 addTarget 함수 사용법.



[예시]

```swift
lazy var pausePlayButton: UIButton = {
        let button = UIButton(type: .system)
        let image = UIImage(named: "pause")
        button.setImage(image, for: .normal)
        button.translatesAutoresizingMaskIntoConstraints = false
        button.tintColor = .white
        
        button.addTarget(self, action: #selector(handlePause), for: .touchUpInside)
        return button
    }()
```

어떤 View안에서 만들어질 요소들은 **closure**로 편하게 만들 수 있어서 좋다.

- `constraint`사용할 예정이므로  `translatesAutoresizingMaskIntoConstraints = false`
- ``tintColor`로 색깔 설정(UIImage)
- **버튼 클릭 처리**하기 위한 `addTarget()`
- `addTarget()` 인자 self에 접근하기 위해서 lazy var로 변경



#### addTarget

[Apple Document](https://developer.apple.com/documentation/uikit/uicontrol/1618259-addtarget)

```
button.addTarget(self, action: #selector(handlePause), for: .touchUpInside)
```

target에 들어가는 것은 the object whose action method is called. 라고 명시되어있다.

handlePause를 가지고 있는 class는 self로 접근가능

action에 있는 selector는 호출 할 메소드를 식별한다. #selector('method name')

for:에는 대부분  `.touchUpInside` 를 사용한다.



```swift
@objc func handlePause() {        
        if isPlaying {
            player?.pause()
            pausePlayButton.setImage(UIImage(named: "play"), for: .normal)
        } else {
            player?.play()
            pausePlayButton.setImage(UIImage(named: "pause"), for: .normal)
        }
        
        isPlaying = !isPlaying
    }
```

action에서 호출할 메소드는 @objc를 해줘야한다.


------

# AVPlayer
참고 링크 : https://wnstkdyu.github.io/2018/05/03/avfoundationprogrammingguide/#Working-with-Metadata

### UISlider
![](https://t1.daumcdn.net/cfile/tistory/990BE94F5C3A267A02)

-----