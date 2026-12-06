# watch-navi-data

워치 내비(러너용 자동 코스) 앱이 쓰는 걷기·달리기용 길 조각.

- `foot/<la칸>_<lo칸>.json` — 0.05° 칸, `[[종류, 0, la0, lo0, dla, dlo, ...], ...]` (1e-5 도 정수 차이)
- 종류: 0 큰길 1 중간길 2 동네길·서비스 3 보행로 4 포장 산책·자전거길 5 비포장·산길 6 계단
- 생성: tesla-webnav/tools/foot_tiles.py (OSM south-korea-latest.osm.pbf)

지도 데이터 © OpenStreetMap contributors, ODbL 1.0 (https://www.openstreetmap.org/copyright)
