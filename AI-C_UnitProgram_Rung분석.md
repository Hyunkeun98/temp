# AI-C Program_260617 — UnitProgram 하위 24개 프로그램 Rung 분석

- 원본: `AI-C Program_260617.smc2` (Sysmac Studio 프로젝트, 모듈 버전 1.66.0.64007)
- 분석 방법: Sysmac Studio에서 인쇄한 `AI-C Program pdf.pdf` (총 164페이지)를 페이지 이미지로 렌더링하여 육안으로 확인
- 대상: `new_Controller_0 > POU > 프로그램 > UnitProgram` 하위 24개 프로그램 (변수 테이블 제외)
- 표기: 각 프로그램의 Rung(네트워크)은 원본에서 좌측 박스에 표시된 번호를 그대로 사용. 번호는 프로그램 내에서 페이지를 넘어가며 이어짐(페이지마다 리셋되지 않음).
- 주의: 일부 Rung은 이미지 상 글자가 작거나 페이지 경계에서 잘려 텍스트를 확신할 수 없는 부분이 있으며, 해당 부분은 "확인 어려움"으로 명시했습니다. 또한 로직상 이상하거나 라벨과 실제 배선이 어긋나 보이는 부분은 "확인 필요"로 표시했으니, 실제 설비에 적용하기 전 반드시 Sysmac Studio 원본에서 재확인하시기 바랍니다.

---

## 1. S001_USet
- **Rung 0**: P_On(Always TRUE) 조건에서 Timer 2개가 동작하여, PT=30 경과 시 PLC_Run을, PT=50 경과 시 SYS_On을 각각 ON시킨다(전원 인가 후 일정 시간 지연되어 순차적으로 시스템 기동 플래그를 세팅).
- **Rung 1 (동작 선택)**: Ts.B.Sys[0].Sw.Auto, ACTION_2, 시작스위치(iSwStart/E101000), HMI 데모시작(Demo_Start_HMI) 중 하나가 ON이거나 이미 자동모드이면서 정지신호(iSwStop, Sw.Stop, Stop_HMI)가 없을 때 자기유지되는 조건이, 모드선택 스위치(Ts.B.Sys[0].Sw.Mode)와 함께 성립하면 Md.Auto(자동모드)를 셋하고, Md.Auto가 아니면 Md.Manual(수동모드)을 셋한다.
- **Rung 2**: Md(설비현재상태표시) 값을 MOVE 명령으로 U01~U13.Sta(각 유닛 스테이션 상태 레지스터)에 순차 복사하여, 전체 유닛의 상태값을 동일하게 반영한다.
- **Rung 3 (Axis Index Data 지정)**: P_On 조건에서 UINT#1, UINT#2 값을 각각 Z1Index, Z2Index에 고정 할당한다(축 인덱스 초기 설정).
- **Rung 4 (Reset - PLC Unit)**: iSwReset(E101102) 입력 시 ResetPLCError, ResetECError, ResetMCError 펑션블록을 동시에 실행하여 PLC, EtherCAT, 모션제어(MC) 에러를 각각 리셋한다.

## 2. S002_ActSet
- **Rung 0 (Touch IO Link Volume)**: ST 코드로 각 IO-Link 채널의 원시 바이트 값을 BYTE_TO_INT로 변환하여 Ts.D.IOLink_Vol[0]~[14] 배열에 저장한다(일부 인덱스는 주석 처리되어 미사용).
- **Rung 1 (제품감지 센서 - IO Link)**: 컨베이어 각 구간(Supply, AIn, Heat, Air, Vision, Belt 등)의 IO-Link 센서 입력을 ProdData.Ss[0]~[17] 비트 배열에 매핑하여 제품 유무를 표시한다.
- **Rung 2 (제품 감지 센서: 외부블럭/내부 그리퍼1·2/내부블럭)**: 외부블럭, 내부 그리퍼1·2, 내부블럭2 입력을 ProdData.Ss[28],[30],[31],[33]에 매핑한다.
- **Rung 3**: 물리 스위치 입력을 내부 플래그로 변환 — iSwStart, iSwReset(에러리셋/ACTION_1/SYS_On 상승엣지/Reset_HMI 포함), iSwStop.
- **Rung 4**: iU01_Prod_Fwd/Bwd 입력을 그대로 Act.Comp[0]/[1](Suply01 전진/후진)로 매핑.
- **Rung 5**: iU01_CvMov_Fwd/Bwd 입력을 각각 Timer(PT=10) 경유 후 Act.Comp[2]/[3](CV 전진/후진)로 출력.
- **Rung 6 (Main Conveyor)**: Act.CmdMem[4] 비교 후 Timer(PT=12) 경유하여 Act.Comp[4]/[5](CV 상승/하강)를 세팅.
- **Rung 7 (Gripper1 Status/Work Alignment 1)**: iU02 입력들을 Act.Comp[10]~[15](Gripper1 관련, AIn01)에 매핑.
- **Rung 8 (Gripper2 Status/Work Alignment 2)**: iU03 입력들(일부 Timer 경유)을 Act.Comp[20]~[25](Gripper2 관련, AIn02)에 매핑.
- **Rung 9 (Heater)**: iU04 Up/Down 신호와 Heater01/02 On/Off 명령을 Act.Comp[30]~[35]에 매핑(Timer 경유 포함).
- **Rung 10 (Suply02)**: iU05 관련 입력을 Act.Comp[40]~[43]에, 회전 상태를 Act.Comp[46]/[47]에 매핑.
- **Rung 11 (Shuttle)**: iU06_Clamp_Fwd/Bwd를 Act.Comp[50]/[51]로 매핑.
- **Rung 12 (Suply03)**: iU06_Prod_Fwd/Bwd를 Act.Comp[52]/[53]로 매핑.
- **Rung 13 (Air)**: Air 상승/하강 및 Blower On/Off를 Act.Comp[60]~[63]로 매핑. ⚠️ 입력 태그명(Air_Down/Air_up)과 출력 라벨(상승/하강)이 반대로 표기된 것처럼 보여 확인 필요.
- **Rung 14 (배출)**: iU08_Prod_Fwd/Bwd를 Act.Comp[66]/[67]로 매핑.
- **Rung 15 (배출 추가)**: 추가 입력을 Act.Comp[68]/[69]로 매핑(라벨 없음).
- **Rung 16 (라인DB)**: 각 유닛의 센서·명령 상태를 MOVE 체인으로 Insert_Sol 구조체에 기록하는 라인 데이터 로깅.
- **Rung 17 (IOLINK DB_BYTE)**: IO-Link 센서 데이터를 LREAL로 변환해 Insert_IOLINK 구조체 + 타임스탬프로 기록하는 데이터 로깅.

## 3. U001_CV
- **Rung 0 (Auto Step Clear)**: Auto 모드 진입 시 Step 워드를 16#1로 초기화, 이탈 시 16#0으로 클리어.
- **Rung 1**: SftS 신호로 스텝 비트 배열을 1비트 좌측 시프트.
- **Rung 2**: 스텝비트/보조비트 조합 OR + 정지스위치 꺼짐 + Auto 모드 조건으로 다음 스텝 진행 트리거.
- **Rung 3**: CV 상승 AND CV 전진(원위치) 상태에서 ProdData.WorkOK[0..19] 배열 전체를 클리어.
- **Rung 4**: 컨베이어 전진 시 위치1의 생산관리 데이터(Mem, NeedWork1/2/3, WorkPass, WorkNo)를 다음 슬롯으로 시프트하는 대형 시프트 레지스터 로직. WorkNo 카운터 증가/한계(30) 리셋 포함.
- **Rung 5**: S.B[0] AND Test_KHK[0] 조건으로 SAux.B[0] 세트 (테스트용 단순 통과).
- **Rung 6**: S.B[1] AND Test_KHK[1] 상태에서 CV 전후진/승강 조합에 따라 다른 Step 코드 분기.
- **Rung 7**: Mem[8] 및 공급2 그리퍼 상태로 Suply02OK/Suply02GripOK 판정.
- **Rung 8**: 비전 판정NG(JudgeNG[14]) 및 위치15 상태로 OutOK(배출 가능) 판정.
- **Rung 9**: 리셋 스위치 3초 유지 시 ProdData 구조체 전체 초기화.
- **Rung 10**: 센서/메모리 배열 검색으로 ProdExist/ProdNotExist 판정.
- **Rung 11**: 각 위치 WorkOK 비트와 공급·배출 상태를 종합해 WorkAble/WorkOK 및 SAux.B[2] 생성.
- **Rung 12**: S.B[3]+Test_KHK[3]+축 원점/위치 상태로 Step 코드 분기.
- **Rung 13**: S.B[4]+Test_KHK[4]+축 원점완료+Busy 아님 조건으로 Step 코드 16#8.
- **Rung 14**: S.B[5]+Test_KHK[5], 축 전진위치 지령/완료 판정.
- **Rung 15**: S.B[6]+Test_KHK[6], 축 후진위치 지령/완료 판정.
- **Rung 16**: S.B[7]+Test_KHK[7]+CV 전진 조건으로 SAux.B[7] 세트.
- **Rung 17**: S.B[8]+Test_KHK[8]+CV 하강 조건으로 SAux.B[8] 세트.
- **Rung 18**: S.B[9]+Test_KHK[9]+CV 후진 조건으로 SAux.B[9] 세트.
- **Rung 19**: S.B[10]+Test_KHK[10] 조건으로 Step 코드 16#1.
- **Rung 20**: S.B[11] AND P_Off(Always FALSE) 조건 — ⚠️ 사실상 비활성화(미사용) 스텝.

## 4. U002_V01
- **Rung 0**: Auto Step Clear (진입 시 1, 이탈 시 0).
- **Rung 1**: SftS로 스텝 비트 배열 시프트.
- **Rung 2**: 스텝비트/보조비트 OR + 정지 꺼짐 + Auto 조건으로 스텝 진행 트리거.
- **Rung 3**: NeedWork/WorkPass 또는 센서·메모리 상태로 비전 미가동 시 ProdData.WorkOK[2](CV Pos3 Vision) 세트.
- **Rung 4**: S.B[0]+WorkAble+비전 미가동+위치3 상태 조건으로 SAux.B[0] 세트.
- **Rung 5**: Auto 상태표시+CV 후진/하강+비전 미가동+위치3 꺼짐 조건에서 NeedWork1/2/3[2] 리셋.
- **Rung 6 (26.07.07 추가, 비전 미장착으로 검사 패스 처리)**: Vs01_Result를 강제로 0으로 MOVE하고 Vs_AutoTrg 세트 — 비전 트리거를 항상 통과 처리.
- **Rung 7 (26.07.07 추가, 비전 패스 처리)**: Vs01_Result 구간 비교 로직은 있으나 P_On 강제 조건으로 사실상 패스(WorkPass) 처리.
- **Rung 8**: S.B[3] 조건만으로 SAux.B[3] 세트 (단순 통과).
- **Rung 9**: S.B[4] 조건에서 Step 코드 16#1.
- **Rung 10~15 (S.B[5]~[10])**: 모두 P_Off(Always FALSE) 조건이 걸려 있어 ⚠️ 사실상 비활성 상태(미사용 스텝).

## 5. U003_Aln01
- **Rung 0**: Auto Step Clear.
- **Rung 1**: SftS로 스텝 비트 배열 시프트.
- **Rung 2**: 스텝비트/보조비트 조합(S.B[0]~[15]) OR + 정지 꺼짐 + Auto 조건으로 스텝 진행.
- **Rung 3**: 그리퍼1 Down/90도/UnGrip 완료 또는 Up+CV하강+작업조건(타이머 경유)으로 ProdData.WorkOK[4](CV Pos5 Aln01) 세트.
- **Rung 4**: S.B[0] 단순 통과로 SAux.B[0] 세트.
- **Rung 5**: S.B[1]에서 그리퍼1 Grip/UnGrip 상태별 Step 코드(16#20/16#1000) 분기.
- **Rung 6**: S.B[2]+WorkAble+위치5 상태+NeedWork2[4]+WorkOK[4] 미완료 조건으로 SAux.B[2] 세트.
- **Rung 7~9**: 그리퍼1 Down/Grip/Up 각 완료 조건으로 SAux.B[3]/[4]/[5] 순차 세트.
- **Rung 10**: 그리퍼1 90도 완료 조건으로 SAux.B[6] 세트.
- **Rung 11~13**: S.B[7]/[8]/[9] 조건만으로 순차 세트(단순 통과).
- **Rung 14~17**: 그리퍼1 Down/UnGrip/Up/0도 각 완료 조건으로 SAux.B[10]/[11]/[12]/[13] 순차 세트.
- **Rung 18**: S.B[14] 단순 통과.
- **Rung 19**: S.B[15] 조건에서 Step 코드 16#4.

## 6. U004_Aln02
U003_Aln01과 동일 구조를 그리퍼2(AIn02)에 대칭 적용한 프로그램.
- **Rung 0~2**: Auto Step Clear, 시프트, 스텝 진행 트리거 (U003과 동일 패턴).
- **Rung 3**: 그리퍼2 Down/90도/UnGrip 완료 또는 Up+CV하강+작업조건으로 ProdData.WorkOK[5](CV Pos6 Aln02) 세트.
- **Rung 4**: S.B[0] 단순 통과.
- **Rung 5**: 그리퍼2 Grip/UnGrip 상태별 Step 코드(16#20/16#1000) 분기.
- **Rung 6**: S.B[2]+WorkAble+위치6 상태+NeedWork2[5]+WorkOK[5] 미완료 조건.
- **Rung 7~10**: 그리퍼2 Down/Grip/Up/90도 각 완료 조건으로 SAux.B[3]~[6] 순차 세트.
- **Rung 11~13**: S.B[7]/[8]/[9] 단순 통과.
- **Rung 14~17**: 그리퍼2 Down/UnGrip/Up/0도 완료 조건으로 SAux.B[10]~[13] 순차 세트.
- **Rung 18**: S.B[14] 단순 통과.
- **Rung 19**: Step 코드 16#4.

## 7. U005_Heat
- **Rung 0~2**: Auto Step Clear, 스텝 시프트, 스텝 진행 트리거 (공통 패턴).
- **Rung 3 (Work Set)**: 타이머 T[52] 또는 (T[50]+센서+Heater Down 실동작) 조건으로 ProdData.WorkOK[6]/[7](Heat01/02 완료) 세트, Heater Down 시 10초 타이머 T[50] 구동.
- **Rung 4**: 히터 센서 2개 모두 감지 시 10초 타이머 T[51] 구동.
- **Rung 5**: CV 하강+센서 미검출 시 15초 타이머 T[52] 구동.
- **Rung 6**: S.B[0] → SAux.B[0] 단순 전달.
- **Rung 7**: S.B[1]에서 Heater Up/Down 실동작별 Step 코드(16#4/16#10) 분기.
- **Rung 8 ("Heater On 생략으로 P_On 처리")**: Heater01/02 On 조건 또는 P_On(상시참)으로 사실상 항상 SAux.B[2] 세트.
- **Rung 9~11**: Heater Down/타이머완료(T[50])/Heater Up 조건으로 SAux.B[3]/[4]/[5] 순차 세트.
- **Rung 12**: S.B[6] 조건에서 Step 코드 16#1 기록.

## 8. U006_Sp02
- **Rung 0~2**: Auto Step Clear, 시프트, 진행 트리거.
- **Rung 3 (Work Set)**: Supply02 하강/180도/그리퍼01후진 완료 또는 타이머 T[22] 조건으로 ProdData.WorkOK[9] 세트, 15초 타이머 T[22] 구동.
- **Rung 4 ("조립완료")**: Supply02 상승/그리퍼01전진/0도 조건 또는 타이머 T[21]로 15초 타이머 구동 및 WorkOK[31](그리퍼02) 세트/리셋.
- **Rung 5**: S.B[0] 단순 전달.
- **Rung 6**: S.B[1]에서 Supply02 각 실동작 상태별 다른 Step 코드 5종 분기.
- **Rung 7**: S.B[2]+WorkAble+Shuttle전진+(메모리/센서 조립 조건) 충족 시 SAux.B[2] 세트.
- **Rung 8~10**: Supply02 하강/그리퍼01전진/상승 조건으로 SAux.B[3]/[4]/[5] 순차 세트.
- **Rung 11**: S.B[6]+180도+Shuttle전진 조건, 10초 타이머 후 Step 코드 16#400.
- **Rung 12~14 (S.B[7]~[9])**: ⚠️ Always FALSE 조건이 걸려 사실상 SAux.B[7]/[8]/[9] 미세트(미사용/확장 예약으로 추정).
- **Rung 15~18**: Supply02 하강/그리퍼01후진/상승/0도 조건으로 SAux.B[10]~[13] 순차 세트.
- **Rung 19**: S.B[14] 조건에서 Step 코드 16#1.

## 9. U007_Sp03
- **Rung 0~2**: Auto Step Clear, 시프트, 진행 트리거.
- **Rung 3 ("Work Complete")**: Memory Shuttle+Suply03 전진 조건으로 15초 타이머 T[72] 후 ProdData.WorkOK[33] 세트, Memory Shuttle 꺼지면 리셋.
- **Rung 4**: Shuttle 후진+Memory Shuttle 조건에서 15초 타이머 T[73] 구동.
- **Rung 5**: S.B[0] 단순 전달.
- **Rung 6**: S.B[1]+축 위치 기동명령 조건에서 Suply03 후진/전진별 Step 코드(16#4/16#8) 분기.
- **Rung 7**: S.B[2]+T[73]+축 위치+센서 조건, WorkOK[33]/[34] 미완료 시 SAux.B[2] 세트.
- **Rung 8**: S.B[3]+전진 실동작+(WorkOK 완료 또는 Memory Shuttle 꺼짐) 조건으로 SAux.B[3] 세트.
- **Rung 9**: S.B[4] 무조건 통과로 SAux.B[4] 세트.
- **Rung 10**: S.B[5]+후진 실동작 조건으로 SAux.B[5] 세트.
- **Rung 11**: S.B[6] 조건에서 Step 코드 16#1.

## 10. U008_Shut
- **Rung 0~2**: Auto Step Clear, 시프트, 진행 트리거.
- **Rung 3 ("Shuttle 공급기억")**: Supply02(하강/0도)+센서/메모리+Shuttle전진+그리퍼01전진 조합으로 Memory Shuttle, Memory CV Pos10 Suply02 세트.
- **Rung 4**: Supply02(상승/0도/그리퍼01전진) 조건으로 위 메모리들을 리셋(사용 후 기억 해제).
- **Rung 5**: S.B[0] 단순 전달.
- **Rung 6**: S.B[1]에서 Shuttle 전진/후진 실동작별 Step 코드(16#4/16#8) 분기.
- **Rung 7 ("반입대기")**: Shuttle전진+Memory Shuttle+Press조립완료+축 위치+Suply03후진+Supply02상승 조건 충족 시 SAux.B[2] 세트.
- **Rung 8**: Shuttle후진 조건으로 SAux.B[3] 세트.
- **Rung 9**: S.B[4] 무조건 통과.
- **Rung 10 ("조립대기")**: Shuttle후진+Memory+Press조립완료+축 위치+Suply03후진+Supply02상승 조건 충족 시 SAux.B[5] 세트.
- **Rung 11**: Shuttle전진 조건으로 SAux.B[6] 세트.
- **Rung 12**: S.B[7] 무조건 통과.
- **Rung 13**: S.B[8] 조건에서 Step 코드 16#1.

## 11. U009_Press
- **Rung 0~2**: Auto Step Clear, 시프트, 진행 트리거.
- **Rung 3 ("Work Complete")**: Shuttle후진+Suply03공급완료+축 위치/토크 기동명령 조건으로 ProdData.WorkOK[34](Press조립완료) 세트, Memory Shuttle 꺼지면 리셋.
- **Rung 4**: S.B[0] 단순 전달.
- **Rung 5**: 축 원점복귀 미완료 조건별 Step 코드(16#80/16#200) 지령.
- **Rung 6**: Shuttle후진+Memory+Suply03완료+Press조립완료 조건으로 SAux.B[2] 세트.
- **Rung 7**: 축 위치/토크 기동명령 조건으로 SAux.B[3] 세트.
- **Rung 8**: 축 Busy+토크 완료+Rdy 상태에서 5초 타이머(T[74]) 후 SAux.B[4] 세트.
- **Rung 9**: S.B[5] 조건에서 Step 코드 16#200.
- **Rung 10**: ⚠️ Always FALSE 조건 — SAux.B[6] 사실상 미세트.
- **Rung 11**: 축 원점복귀 완료 조건으로 SAux.B[7] 세트.
- **Rung 12**: S.B[8] 무조건 통과.
- **Rung 13**: 축 위치 기동명령 조건으로 SAux.B[9] 세트.
- **Rung 14**: S.B[10] 조건에서 Step 코드 16#4.

## 12. U010_Air
- **Rung 0~2**: Auto Step Clear, 시프트, 진행 트리거.
- **Rung 3 ("Work Set")**: 타이머 T[42] 완료 시 WorkOK[10](Air01) 세트, T[40]+센서+Air하강 조건으로 WorkOK[11](Air02) 세트, Air하강 시 블로우타임 타이머 T[40] 구동.
- **Rung 4**: 센서 2개 모두 감지 시 15초 타이머 T[41] 구동.
- **Rung 5**: Air하강+센서 미검출 시 15초 타이머 T[42] 구동.
- **Rung 6**: S.B[0] 단순 전달.
- **Rung 7**: Air 상승/하강 실동작별 Step 코드(16#4/16#10) 분기.
- **Rung 8**: WorkAble+T[41]+WorkOK[10] 조건으로 SAux.B[2] 세트.
- **Rung 9~11**: Air하강/타이머완료(T[40])/Air상승+Air01Off 조건으로 SAux.B[3]/[4]/[5] 순차 세트.
- **Rung 12**: S.B[6] 조건에서 Step 코드 16#1.

## 13. U011_V02
- **Rung 0~2**: Auto Step Clear, 시프트, 진행 트리거.
- **Rung 3**: S.B[4] 또는 타이머 T[55] 완료 시 ProdData.WorkOK[12](Vision) 세트.
- **Rung 4**: WorkAble 상태에서 Vision 센서 감지/미검출에 따라 각각 T[54]/T[55] 타이머 구동.
- **Rung 5**: S.B[0] 단순 전달.
- **Rung 6**: S.B[1] 조건에서 Step 코드 16#200.
- **Rung 7**: WorkAble+T[54] 완료+WorkOK[12] 미완료 조건으로 SAux.B[2] 세트.
- **Rung 8**: S.B[3] 무조건 통과.
- **Rung 9**: WorkOK[12] 완료 조건으로 SAux.B[4] 세트.
- **Rung 10**: S.B[5] 조건에서 Step 코드 16#200.
- **Rung 11**: ⚠️ Always FALSE 조건 — SAux.B[6] 사실상 미세트.
- **Rung 12~14**: S.B[7]/[8]/[9] 무조건 통과.
- **Rung 15**: S.B[10] 조건에서 Step 코드 16#4.

## 14. U012_Out
- **Rung 0~2**: Auto Step Clear, 시프트, 진행 트리거.
- **Rung 3**: CV Pos15Out 센서 감지 시 ProdData.NeedWork5[14] 세트.
- **Rung 4 ("Work OK")**: CV하강+타이머(T[62]) 완료, 또는 배출전진+센서+NeedWork5 조건으로 WorkOK[14] 세트, 조건 미충족 시 15초 타이머 T[62] 구동.
- **Rung 5**: S.B[0] 단순 전달.
- **Rung 6**: S.B[1] 조건에서 Step 코드 16#4.
- **Rung 7**: WorkAble+센서+NeedWork5[14]+WorkOK[14] 미완료+축Busy 아님 조건으로 SAux.B[2] 세트.
- **Rung 8**: 배출전진 조건으로 SAux.B[3] 세트.
- **Rung 9**: S.B[4] 무조건 통과.
- **Rung 10**: 배출후진 조건으로 SAux.B[5] 세트.
- **Rung 11**: S.B[6] 조건에서 Step 코드 16#1.

## 15. U013_OutCV
- **Rung 0~2**: Auto Step Clear, 시프트, 진행 트리거.
- **Rung 3**: CV Pos17 In 감지+Pos18 Out 미검출 조건으로 15초 타이머 구동, 센서 조합으로 WorkAble_OutCV(반입 가능 여부) 판정.
- **Rung 4 ("Step Data")**: 센서 조합+배출후진+7초 타이머(T[63])로 Step 코드(WORD#2/8/20) 상황별 기록.
- **Rung 5 ("CV Run")**: 축 원점(OrgOK) 리셋 또는 완료 시 SAux.B[1] 세트.
- **Rung 6**: 축 위치번호(UINT#2) 지령 후 Done 상태면 SAux.B[2] 세트.
- **Rung 7 ("배출전진")**: 5초 타이머 후 SAux.B[3] 세트.
- **Rung 8 ("배출전진")**: 실동작 완료 조건으로 SAux.B[4] 세트(태그 코멘트 없어 정확한 명칭 확인 어려움).
- **Rung 9 ("배출후진")**: 실동작 완료 조건으로 SAux.B[5] 세트(태그 코멘트 없어 정확한 명칭 확인 어려움).
- **Rung 10**: S.B[6] 조건에서 Step 코드 16#1.

## 16. Command_Act
전체 46개 Rung, 크게 두 구간으로 구성됨: Rung 0~21은 각 액추에이터 동작의 "허용조건(Able)"을 계산하는 인터록 로직, Rung 22~45는 Auto/Manual 모드에 따라 실제 동작 "명령(Cmd)"을 생성하는 표준 템플릿(Md.Auto+스텝시퀀스+Able 조건 / Md.Manual+HMI스위치, 반대방향 명령으로 자기유지 해제)이 액추에이터별로 반복됨.

- **Rung 0**: Main Air On/Off 허용(Act.Able[6]/[7])을 상시 활성화.
- **Rung 1**: Supply01 전진 허용은 CV상승+CV후진+위치센서 미검출 조건, 후진 허용은 상시.
- **Rung 2**: CV 전진/후진 허용을 그리퍼1·2 상태, CV 센서, Heater/Supply02/Air 상태 등을 조합해 산출.
- **Rung 3**: CV 하강/상승 허용을 각각 다른 조건 조합으로 산출.
- **Rung 4**: CV하강 또는 (그리퍼1 0°+Down) 조건으로 Gripper1 UnGrip/Grip 허용 동시 발생.
- **Rung 5**: Gripper1 Up 상태에서 0°/90° 회전 허용.
- **Rung 6**: Gripper1 Grip/UnGrip 상태로 상승 허용, 추가 조건으로 하강 허용.
- **Rung 7 (26.06.18 임시 추가)**: Gripper2용 Grip/UnGrip 허용 — Rung4와 대칭.
- **Rung 8**: Gripper2 Up 상태에서 0°/180° 회전 허용.
- **Rung 9 (26.06.18 임시 추가)**: Rung6과 동일 패턴을 Gripper2에 적용.
- **Rung 10~12**: Heater 상승/하강, Heater01/02 On/Off 허용.
- **Rung 13 (26.06.18 임시 추가)**: Supply02 상승/하강 허용 — Shuttle/CV/그리퍼 상태 등 다수 조건을 조합한 복잡한 인터록(세부 조건 완전 단순화 어려움).
- **Rung 14~15**: Supply02 그리퍼 전후진, 0°/180° 허용.
- **Rung 16~17**: Shuttle 전후진, Supply03 전후진 허용.
- **Rung 18~19 (18은 26.06.18 임시 추가)**: Blower 상승/하강, On/Off 허용.
- **Rung 20~21 (20은 26.06.18 임시 추가)**: Out01/Out02 전후진 허용.
- **Rung 22~45 (Command 구간)**: 각 액추에이터(Main Air, Supply01, CV, Gripper1/2, Heater01/02, Supply02, Shuttle, Supply03, Blower, Out01/02)에 대해 표준 Auto/Manual 명령 생성 템플릿 반복. 특기사항:
  - Rung 29 (Gripper2 Grip/UnGrip): 코멘트에 "공압은 정상이나, 중간 레귤레이터 문제로 작동X 수리 필요"라고 명시 — ⚠️ 현재 고장으로 미작동 상태.
  - Rung 33~34: Heater01/02 On 후 300 단위 경과를 감지하는 예열완료 판정용 타이머(T[38]/T[39]).

## 17. Command_Ax
서보축(Ax[1]~Ax[4]) 4개 축에 대해 원점복귀/조그/인칭/위치이동 명령 생성이 축별로 대칭 반복되는 구조.

- **Rung 0-3**: 각 축 Ready 시 원점복귀 허용(Able.Org) 활성화.
- **Rung 4-7**: 각 축 Ready 시 조그 정/역방향 허용(Able.JogCW/CCW) 활성화.
- **Rung 8-11**: 각 축 이동가능(MoveAble) 시 인칭 허용(Able.Inch) 활성화.
- **Rung 12-15**: 각 축 MoveAble 시 위치기동 허용(Able.Pos[0~2]) 활성화. 축1은 CV상승·후진+공급01센서 조건, 축2는 Shuttle후진 조건이 추가로 붙고, 축3·4는 별도 인터록 없음.
- **Rung 16**: 4축 서보온 상태 종합 판정 및 실린더 스위치로 축그룹 서보 Set/Reset, 4축 모두 서보온 시 램프 점등.
- **Rung 17-20**: 시스템On 시 서보온 Set, 수동모드 스위치로 서보온 토글(축별 반복).
- **Rung 21-24**: 시스템On, 수동정지, 축 에러 시 축정지 명령(축2만 토크 조건 추가로 다름).
- **Rung 25-28**: 서보리셋 스위치 또는 HMI 에러리셋 시 각 축 에러리셋 명령.
- **Rung 29-32**: 수동모드 원점 스위치로 원점복귀 명령 자기유지, 각 축 지정 스텝 신호로 해제(번지만 다르고 구조 동일).
- **Rung 33-36**: 수동모드 조그 정/역 명령(축별 반복).
- **Rung 37-40**: 수동모드 인칭 명령 자기유지(자동모드 경로는 상시 FALSE로 미사용).
- **Rung 41-44**: 위치번호(Cmd.Pos_No) 기반 인덱스 위치이동 트리거(축별 반복).
- **Rung 45-52**: 수동모드 위치1/2 스위치로 위치이동 명령 자기유지. 축1·4는 유닛그룹 Ready 조건 추가, 축2 일부는 자동 분기가 스텝신호로 대체, 축3 위치2는 별도 리셋 로직(Rung53과 연동) 있음.
- **Rung 53**: 축3 위치2 명령 시 0.7초 타이머 후 내부비트 b1 세트 — Rung50 자기유지 해제에 사용.
- **Rung 54 (Servo_DB)**: 축1·2의 위치/속도/토크값을 상시 Insert_Servo 구조체에 기록하는 모니터링 데이터 수집(축3·4는 미포함).

## 18. Command_Out
액추에이터 명령(Act.Cmd)을 실제 물리 출력 접점(E1101xx 등)으로 매핑하는 프로그램.

- **Rung 0**: 상시 적색 램프 점등.
- **Rung 1**: Main Air Off 명령이 꺼져 있는 동안 급기 출력 유지.
- **Rung 2~3**: CV 전후진/승강 명령을 그대로 출력에 연결.
- **Rung 4~6**: Gripper1 하강/Grip·UnGrip/회전 명령을 출력에 연결. ⚠️ Rung6에서 0°/90° 명령과 출력 라벨("180도"/"0도")이 뒤바뀐 것처럼 보여 확인 필요.
- **Rung 7~9**: Gripper2 하강/전후진/회전 명령을 출력에 연결. ⚠️ Rung9도 Gripper1과 반대 방향으로 라벨이 매핑된 것처럼 보임.
- **Rung 10**: Heater 하강 명령 출력.
- **Rung 11~13**: Supply02 하강(반전 로직)/회전/그리퍼 전후진 출력.
- **Rung 14**: ⚠️ Shuttle 전후진 명령이 "Air01 On/Off" 출력으로 연결되어 있어 라벨과 실제 기능이 맞지 않아 보임 — 확인 필요.
- **Rung 15**: Blower On 명령 출력이나 ⚠️ 코멘트 라벨이 "조립공급 그리퍼02 후진x"로 되어 있어 불일치.
- **Rung 16**: Supply03 전후진 — 1단은 즉시, 2단은 타이머(T[10]/T[11])로 지연된 시퀀스 출력.
- **Rung 17~18**: Blower 하강, Out01 전후진 출력.
- **Rung 19**: Out02 전후진 매핑으로 추정되나 라벨 텍스트 확인 불가.
- **Rung 20 (흡착패드)**: 흡착패드1~4 명령을 출력에 연결, 유닛그룹 Ready 시 흡착패드 명령 전체 초기화.

## 19. Vision
- **Rung 0**: 테스트 접점/자동트리거/에러리셋 스위치로 비전 명령요청·트리거·에러리셋 코일 구동.
- **Rung 1**: 비전 처리중 신호를 현재 씬 번호에 따라 Vs01_Busy/Vs02_Busy로 분배.
- **Rung 2**: 비전 결과값을 Vs01_Result/Vs02_Result로 상시 복사.

## 20. Alarm
- **Rung 0**: 10초 타이머로 1초마다 PLC 에러 레벨/코드를 읽고, 특정 코드(DWORD#16#44650000)면 분기하여 PLC 에러를 리셋.
- **Rung 1**: 리셋 스위치로 ALRM 배열(경보 비트 전체) 초기화.
- **Rung 2**: CV 하강·후진 조건에서 30초 타이머(T[90]) 구동 — 이후 위치확인 트리거로 사용.
- **Rung 3~4**: 각 위치(0~14)별 메모리·센서 위치 비교(XOR)로 불일치 시 개별 타이머를 거쳐 ALRM[10]~[24] 세트. ⚠️ 위치 1,3,8,12,13,14 분기는 Always FALSE 접점이 직렬로 걸려 있어 사실상 항상 비활성.
- **Rung 5~15**: 각 액추에이터의 지시(Cmd) 후 완료(Comp) 신호가 타임아웃(50 단위) 내 오지 않으면 FB_ALRM으로 해당 ALRM 비트 세트 — 전 액추에이터에 동일 패턴 반복. ⚠️ Suply01 전후진과 CV 상승/하강이 동일한 ALRM_Chk 번호(30/31)를 중복 사용 — 확인 필요.
- **Rung 16**: ALRM[0..98] 배열을 검색해 활성 알람이 있으면 Md.Err_H를 세트하고 위치를 Md.Err_Code로 표시.

## 21. SolenoidCounter
- **Rung 0~27**: 각 솔레노이드/실린더 동작에 대해 지시~완료 사이 경과시간을 10ms 타이머로 측정하고 잔여시간을 계산해 Insert_SolCount 구조체(out0~out27)에 기록하는 동일 패턴이 액추에이터별로 반복 — 각 솔레노이드의 동작 소요시간을 모니터링하기 위한 로직.

## 22. TimingChart
- **Rung 0**: 각 유닛의 특정 공정 신호(반입, 그리퍼 하강, Up, UnGrip, Air On, 배출 등)가 발생할 때마다 Insert_TimingChart.Unit0~Unit7 카운터를 증가시키고 현재시각을 Unit_Time에 기록 — 공정 단계별 발생 횟수·시각을 집계하는 타이밍 기록용 로직. 일부 접점 라벨은 페이지 경계에서 잘려 정확한 태그명 확인이 어려움.

## 23. AI_NA
- **Rung 0**: ST 코드로 BS_ResultLevel에 _MLE_Result[0].Level 값을 대입하고, 값이 1/2/3이면 각각 BS_Level1/2/3을 TRUE로 설정 — AI 판정 결과 레벨을 불리언 플래그로 변환.

## 24. Timer_work_time
공정 스텝별 소요시간(택트타임)을 측정·기록·재배열하는 프로그램.

- **Rung 0**: CV 상승 AND CV 전진 조건에서 timer_test 비트 세트.
- **Rung 1-3**: 축(X/Z/CV) 위치와 지령 위치번호 비교로 able_0/able_10/able_11 플래그 갱신.
- **Rung 4-11**: 유닛(U02~U10)별 스텝 진행/완료 신호에 따라 able_2,4,5,6,7,9,10,11 갱신.
- **Rung 12**: 유사 패턴이나 Set 조건이 SAux 비트 대신 타이머 T[63] 접점으로 되어 있어 다른 Rung과 다름.
- **Rung 13-18**: able_x 상승엣지에서 각 Sensor/Servo_Index 카운터를 1씩 증가.
- **Rung 19**: CV전진 상승엣지에서 각 chk_time 값을 초기화(다음 사이클 준비).
- **Rung 20**: 각 able_x에 대응하는 누적타이머(대부분 20초, 일부 40초)로 경과시간을 누적 후 chk_time_N에 복사. ⚠️ 일부(timer_2, worktime_10/11/14 등) 번호 매핑이 어긋나 보이는 부분이 있어 확인 필요.
- **Rung 21~22**: chk_time_2를 나노초/밀리초 단위로 변환.
- **Rung 23**: CV전진 상승엣지에서 Seq_No(공정 순번) 증가.
- **Rung 24 (대형 단일 네트워크, 139~162페이지)**: Seq_No 값에 따라 각 스텝 체크타임을 이력 배열(Test_tact_time_Time[index].Stp_N)에 순차 저장하는 이력 관리 로직. Seq_No가 15 초과 시 뺄셈으로 인덱스를 계산하는 별도 분기 존재. (페이지 사이 숫자 붙은 상자는 새 Rung이 아니라 하나의 Rung 24 내부에서 페이지 넘김을 잇는 커넥터 라벨임.)
- **Rung 25**: 유닛그룹 HMI Ready 상승엣지에서 Seq_No 리셋 및 이력 배열 전체 클리어.
- **Rung 26**: move_trig 접점에서 이력 배열 앞 10개를 Test_tact_time_Time_total[130]부터 복사.
- **Rung 27**: global_mv_trig 접점에서 200개 요소를 글로벌 변수(Test_tact_time_Time_total_G)로 복사.
- **Rung 28 (마지막 Rung)**: mov2_trig 상승엣지에서 mov_index<140이면 각 스텝 값을 stp_N[mov_index] 배열로 순차 복사하며 인덱스 증가, 140 이상이면 인덱스 리셋 — 배열을 스텝별로 재배열하는 반복 루프.

---

## 전체적으로 확인이 필요해 보이는 항목 (요약)
- **U006_Sp02** Rung 12~14, **U009_Press** Rung 10, **U011_V02** Rung 11, **U002_V01** Rung 10~15, **U001_CV** Rung 20: Always FALSE 조건으로 사실상 비활성화된 스텝들 — 의도된 예약 스텝인지, 원래 있어야 할 조건이 잘못 지워진 것인지 확인 권장.
- **Alarm** Rung 3~4: 특정 위치 알람 분기가 Always FALSE로 막혀 있음.
- **Alarm** Rung 5~6: Suply01과 CV 상승/하강에 동일한 ALRM_Chk 번호(30/31)가 중복 사용된 것으로 보임.
- **Command_Out** Rung 6, 9, 14, 15: 코멘트 라벨과 실제 배선(각도 방향, Shuttle→Air 매핑 등)이 서로 맞지 않아 보이는 부분.
- **Timer_work_time** Rung 20: chk_time/worktime 번호 매핑이 일부 어긋나 보임.
- **Command_Act** Rung 29: Gripper2 Grip/UnGrip이 "레귤레이터 문제로 수리 필요"라는 코멘트로 현재 고장 표시됨.

위 항목들은 이미지 관찰 기반 추정이므로, 실제 조치 전 Sysmac Studio 원본에서 반드시 재확인하시기 바랍니다.
