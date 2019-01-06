# 목차
* [AppDelegate](#appdelegate)
* [Closure](#Closure)
* [CollectionView](#collectionview)
* [UIButton-addTarget](#UIButton-addTarget)

# AppDelegate
# Closure
# CollectionView
---
# UIButton-addTarget

#### Pause-Play Button

`controlsContainerView` 안에 있는 Button을 만들자

```swift
lazy var pausePlayButton: UIButton = {
        let button = UIButton(type: .system)
        let image = UIImage(named: "pause")
        button.setImage(image, for: .normal)
        button.translatesAutoresizingMaskIntoConstraints = false
        button.tintColor = .white
        button.isHidden = true
        
        button.addTarget(self, action: #selector(handlePause), for: .touchUpInside)
        return button
    }()
```

어떤 View안에서 만들어질 요소들은 closure로 편하게 만들 수 있어서 좋다.

- `constraint`사용 하니까 `translatesAutoresizingMaskIntoConstraints = false``
- ``tintColor`로 색깔 설정(이미지니까)
- 처음에는 나올 필요 없으니 `isHidden = true`
- 버튼 클릭 처리하기 위한 `addTarget()`
- `addTarget()` 인자 self에 접근하기 위해서 lazy var로 변경



```swift
 var player: AVPlayer?
    
    private func setupPlayerView() {
        	...
        }
    }
```

이제 player를 다른 함수에서도 접근할 수 있게 밖에서 선언해준다.



```swift
var isPlaying = false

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

handlePause에서는 pause, play를 한 곳에서 처리하게 되는데 이것을 판단하기 위한 flag 변수인 `isPlaying` 을 선언

`isPlaying = !isPlaying`

재밌는 표현이다.

---
