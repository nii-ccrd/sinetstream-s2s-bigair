ビッグエアの練習・試技を撮影するカメラのDraftです。Camera Eventと姿勢のObservationを、撮影元のカメラと観測時刻に結び付けます。映像の送信・録画やSessionへの関連付け、閲覧権限はS2Sで扱います。

## 撮影元の識別

トピックは `s4s/v1/bigair/camera/v1/<device-id>/<entity-id>/<message-type>` です。Device ID（`device-id`）はS2Sに登録したカメラのDevice UUID、Entity ID（`entity-id`）は `jump-main` のような運用上のカメラ名です。S2Sが送信を許可したエッジ機器は、カメラのUUIDを使って代理送信できます。ObservationをSessionに結び付ける情報はS2Sで管理します。

## Camera EventとRecordingの参照（`event`）

| `event/name` | 意味 | 解決済み観測時刻（`bt + t`） |
| --- | --- | --- |
| `recording_started` | 撮影・録画開始 | 開始した時刻 |
| `recording_stopped` | 撮影・録画終了 | 終了した時刻 |
| `marker` | 撮影中に付けた確認点 | マーカーを付けた時刻 |
| `recording_ref` | Recordingの区間への参照 | 録画区間の開始時刻 |

`recording_ref` には `media/id` と正の `media/duration`（単位 `s`）が必要です。区間は開始時刻を含み、開始時刻に継続時間を加えた終了時刻を含みません。Recordingが後から登録された場合も、区間の開始時刻を送ります。他のイベントには `media/id` を任意で添えられます。`media/id` はS2SがRecordingを参照するための安定した参照IDです。映像だけを送るアプリを使う場合も、S2Sが保存を確認してRecordingの参照を通知できます。閲覧先はS2Sが権限を確認したうえで提供します。

## 姿勢観測（`periodic`）

1サンプルは1フレームにある1人分の推定結果です。非負整数の `pose/frame_index` と `pose/person_index` を必須とし、単位には `count` を使います。フレーム番号はカメラと `meta/boot_id` の組の中で使います。`pose/person_index` はそのフレーム内の検出番号です。追跡できる場合は、同じカメラの連続した追跡区間でだけ有効な `pose/track_id` を文字列で添えられます。照合できるRecordingがある場合は `media/id` も添えられます。被写体は未同定を前提とします。

| 座標 | 意味と条件 |
| --- | --- |
| 2D `pose/<joint>/x`、`pose/<joint>/y` | COCO17の関節名を使います。元の映像フレームの左上が原点で、右が `x`、下が `y` の正方向です。左右端・上下端がそれぞれ0と1になるよう正規化し、単位は省略します。360度映像では元の全周フレームの座標を使います。関節を記録するときは2成分をそろえます。 |
| 3D `pose3d/<joint>/x`、`pose3d/<joint>/y`、`pose3d/<joint>/z` | COCO17の関節名を使い、関節を記録するときはメートル（`m`）で3成分をそろえます。`pose3d/space` には文字列 `body` を置きます。人体基準の原点は左右の股関節の中点で、本人から見た右・前・上をそれぞれ `x`・`y`・`z` の正方向とする右手系です。3Dを含むパックでは、推定方法、尺度や校正、座標系を参照できる `meta/config_id` を最初のサンプルの前に置きます。 |

2Dのみ、3Dのみ、または両方を一つのサンプルに含められます。少なくとも一つの関節の座標の組を含め、推定できなかった関節は省略します。人体基準の向きやメートル尺度が決まらない場合は2Dを利用できます。会場基準の3D座標や複数カメラからの三角測量は今後の拡張候補です。

同一フレームの複数人には、同じ観測時刻とフレーム番号を使い、人ごとに異なる検出番号と `meta/seq` を割り当てます。サンプルの識別子は `(device-id, meta/boot_id, meta/seq)` です。イベントと姿勢観測を同じ `device-id` と `meta/boot_id` で送る場合にも、サンプル番号は重複させません。再送では観測時刻とサンプルの識別子を維持します。
