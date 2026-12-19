# 국내 마라톤 대회 일정 데이터

[마라톤온라인(roadrun.co.kr)](http://www.roadrun.co.kr/schedule/list.php)의 대회 일정을 매일 한 번 수집해 JSON으로 저장합니다. 마라톤 일정 안드로이드 앱이 이 JSON을 읽습니다.

원본: [pilyeooong/kr-marathon-schedule](https://github.com/pilyeooong/kr-marathon-schedule) (MIT) 를 가져와 날짜별 스냅샷 저장을 빼고, 빈 데이터 덮어쓰기 방지를 넣었습니다.

## 자동 갱신

`.github/workflows/scrape.yml` 이 매일 새벽 3시 17분(KST)에 `python scrap.py` 를 실행하고, `marathon_data/` 가 바뀌었으면 커밋합니다.
Actions 탭 › Scrape Marathon Data › **Run workflow** 로 바로 실행할 수도 있습니다.

## 앱에서 읽는 주소

| 파일 | 주소 |
|---|---|
| 전체 (올해 + 내년) | `https://raw.githubusercontent.com/HdongMi/kr-marathon-schedule/main/marathon_data/latest-marathon-schedule.json` |
| 연도별 | `https://raw.githubusercontent.com/HdongMi/kr-marathon-schedule/main/marathon_data/2027_latest-marathon-schedule.json` |

## 직접 실행

```bash
pip install -r requirements.txt
python scrap.py              # 목록 + 대회별 상세 (약 10분)
python scrap.py --no-detail  # 목록만 (빠름)
```

새로 모은 대회 수가 기존의 절반보다 적으면 저장하지 않습니다 (`scrap.py` 의 `MIN_KEEP_RATIO`).

## 데이터 형식

```json
{
  "year": "2027", "date": "1/1", "month": 1, "day": 1, "day_of_week": "금",
  "event_name": "2027 제11회 새해일출런",
  "tags": ["하프", "10km", "5km"],
  "location": "신정교하부육상트랙구장",
  "organizer": ["(사)대한생활체육마라톤협회"],
  "phone": "...", "event_id": "41942", "homepage": "http://...", "email": "...",
  "representative": "...", "start_time": "09:00", "region": "서울",
  "venue_detail": "...", "registration_period": "2026년10월28일~2026년12월14일",
  "description": "...", "latitude": 37.51, "longitude": 126.88, "map_address": "..."
}
```

`event_id` 부터 `map_address` 까지는 원문에 값이 없으면 빠질 수 있습니다.

## 라이선스

MIT License — 원 저작자 pilyeooong. `LICENSE` 참고.
