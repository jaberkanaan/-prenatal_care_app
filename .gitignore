🩺 Prenatal Care App — Full Development Specification

Flutter (iOS & Android) | Multi-language | Patient & Doctor Roles

━━━━━━━━━━━━━━━

📐 ARCHITECTURE OVERVIEW

prenatal_care_app/
├── lib/
│ ├── main.dart
│ ├── app.dart # MaterialApp, theme, locale
│ ├── l10n/ # Arabic / English / etc.
│ ├── core/
│ │ ├── models/
│ │ ├── services/
│ │ ├── utils/
│ │ └── constants/
│ ├── features/
│ │ ├── auth/
│ │ ├── home/
│ │ ├── prenatal/
│ │ ├── birth/
│ │ ├── postpartum/
│ │ ├── alerts/
│ │ └── profile/
│ └── shared/
│ ├── widgets/
│ └── theme/

━━━━━━━━━━━━━━━

1️⃣ CORE MODELS

// lib/core/models/patient_model.dart
class PatientModel {
String id;
String name;
DateTime dateOfBirth;
String bloodType; // A+, A-, B+, O+, AB+, etc.
int gravida;
int para;
String allergies;
String notes;
DateTime? lmp; // Last Menstrual Period
double weightKg;
double heightM;
DateTime? nextVisitDate;
String assignedDoctorId;
String language; // 'en' | 'ar' | ...

// ── Computed ──────────────────────────────────────
int get gestationalAgeDays =>
lmp == null ? 0 : DateTime.now().difference(lmp!).inDays;

int get gestationalAgeWeeks => gestationalAgeDays ~/ 7;
int get gestationalAgeDaysRemainder => gestationalAgeDays % 7;

/// EDD = LMP + 280 days (Naegele's rule)
DateTime? get edd => lmp?.add(const Duration(days: 280));

/// BMI = weight(kg) / height(m)²
double get bmi => weightKg / (heightM * heightM);

String get bmiCategory {
if (bmi < 18.5) return 'Underweight';
if (bmi < 25.0) return 'Normal';
if (bmi < 30.0) return 'Overweight';
return 'Obese';
}

int get trimester {
if (gestationalAgeWeeks <= 13) return 1;
if (gestationalAgeWeeks <= 26) return 2;
return 3;
}
}



// lib/core/models/doctor_model.dart
class DoctorModel {
String id;
String name;
String specialty; // Obstetrician / Midwife
String clinicName;
String phone;
List<String> patientIds;
}



// lib/core/models/visit_model.dart
class VisitModel {
String id;
String patientId;
int weekNumber; // e.g. 12, 16, 20 …
String title;
DateTime? scheduledDate;
bool isDone;
String notes;
List<InvestigationResult> results;
}

class InvestigationResult {
String testName;
String value;
String unit;
String referenceRange;
String advice; // auto-generated suggestion
DateTime recordedAt;
}



// lib/core/models/birth_model.dart
class BirthModel {
String patientId;
DateTime? labourStartTime;
DateTime? deliveryTime;
String birthType; // Normal / C-Section / Assisted
double babyWeightKg;
double babyLengthCm;
int apgar1min;
int apgar5min;
String notes;

int get apgarTotal => apgar1min + apgar5min; // display per standard
String get apgarCategory {
// 5-min APGAR is what matters clinically
if (apgar5min >= 7) return 'Normal';
if (apgar5min >= 4) return 'Moderate concern';
return 'Requires immediate attention';
}
}

━━━━━━━━━━━━━━━

2️⃣ FORMULAS & CALCULATIONS UTILITY

// lib/core/utils/pregnancy_calculator.dart
import 'package:intl/intl.dart';

class PregnancyCalculator {

/// Gestational Age from LMP
static Map<String, int> gestationalAge(DateTime lmp) {
final days = DateTime.now().difference(lmp).inDays;
return {'weeks': days ~/ 7, 'days': days % 7};
}

/// EDD — Naegele's Rule: LMP + 280 days
static DateTime edd(DateTime lmp) => lmp.add(const Duration(days: 280));

/// BMI
static double bmi(double weightKg, double heightM) =>
weightKg / (heightM * heightM);

static String bmiCategory(double bmi) {
if (bmi < 18.5) return 'Underweight';
if (bmi < 25.0) return 'Normal weight';
if (bmi < 30.0) return 'Overweight';
return 'Obese';
}

/// Trimester
static int trimester(int weeks) {
if (weeks <= 13) return 1;
if (weeks <= 26) return 2;
return 3;
}

/// Recommended weight gain by pre-pregnancy BMI
static String weightGainAdvice(double bmi) {
if (bmi < 18.5) return 'Recommended gain: 12.5–18 kg';
if (bmi < 25.0) return 'Recommended gain: 11.5–16 kg';
if (bmi < 30.0) return 'Recommended gain: 7–11.5 kg';
return 'Recommended gain: 5–9 kg (consult doctor)';
}
}

━━━━━━━━━━━━━━━

3️⃣ HOME TAB

// lib/features/home/home_screen.dart

class HomeScreen extends StatelessWidget {
@override
Widget build(BuildContext context) {
final patient = context.watch<PatientProvider>().current;
final calc = PregnancyCalculator;

return Scaffold(
body: ListView(
padding: const EdgeInsets.all(16),
children: [

// ── Trimester Banner ─────────────────────────
TrimesterBadge(trimester: patient.trimester),

// ── Gestational Age Card ──────────────────────
InfoCard(
title: 'Gestational Age',
value:
'${patient.gestationalAgeWeeks} weeks + '
'${patient.gestationalAgeDaysRemainder} days',
),

// ── EDD ───────────────────────────────────────
InfoCard(
title: 'Estimated Due Date (EDD)',
value: patient.edd != null
? DateFormat('dd MMM yyyy').format(patient.edd!)
: 'Enter LMP',
),

// ── BMI Visual Bar ────────────────────────────
BmiBarWidget(bmi: patient.bmi, category: patient.bmiCategory),

// ── Editable Fields ───────────────────────────
EditableField(
label: 'Last Menstrual Period (LMP)',
type: FieldType.date,
onSave: (v) => patient.lmp = v,
),
EditableField(
label: 'Weight (kg)',
type: FieldType.number,
onSave: (v) => patient.weightKg = double.parse(v),
),
EditableField(
label: 'Height (m)',
type: FieldType.number,
onSave: (v) => patient.heightM = double.parse(v),
),
EditableField(
label: 'Next Visit Date',
type: FieldType.date,
onSave: (v) => patient.nextVisitDate = v,
),

// ── Doctor Communication Banner ───────────────
DoctorMessageBanner(doctorId: patient.assignedDoctorId),
],
),
);
}
}

━━━━━━━━━━━━━━━

4️⃣ PRENATAL TAB — 11-Visit Schedule (Barwon Health Protocol)

// lib/core/constants/prenatal_visits.dart

const List<Map<String, dynamic>> prenatalVisits = [
{
'visit': 1,
'label': 'Confirmation of Pregnancy (GP)',
'weeks': 'Early',
'investigations': [
'Urine pregnancy test / β-hCG',
'Blood group & Rh factor',
'Full Blood Count (FBC)',
'Rubella immunity',
'Hepatitis B surface antigen',
'HIV screening',
'Syphilis (VDRL/RPR)',
'Down syndrome/genetic screening (NIPT/First Trimester Screen)',
'Pap smear if due',
],
'advice': 'Confirm pregnancy, start folic acid 400–800 mcg/day, '
'avoid alcohol/smoking, register with maternity clinic.',
},
{
'visit': 2,
'label': 'First Antenatal Visit',
'weeks': '12–16',
'investigations': [
'Review blood results',
'Blood pressure & pulse',
'Weight & BMI',
'Urine dipstick (protein, glucose)',
'Discuss genetic screening if not done',
'Nuchal translucency ultrasound (if 11–13+6 wks)',
],
'advice': 'Discuss care model, start iron if FBC low, '
'book morphology scan at 18–20 weeks.',
},
{
'visit': 3,
'label': 'Morphology Ultrasound',
'weeks': '18–20',
'investigations': [
'Anatomy ultrasound (fetal morphology)',
'Placenta location',
'Amniotic fluid index (AFI)',
'Fetal biometry: BPD, HC, AC, FL',
],
'advice': 'Review results for structural anomalies. '
'Check placental site — note if low-lying.',
},
{
'visit': 4,
'label': 'Mid-Pregnancy Review',
'weeks': '20–22',
'investigations': [
'Blood pressure',
'Fundal height measurement',
'Fetal heart rate',
'Review ultrasound findings',
'Order OGTT (to be done at 26–28 wks)',
],
'advice': 'Discuss fetal movements, iron/calcium supplements, '
'dental check, sleep position (left lateral).',
},
{
'visit': 5,
'label': '28-Week Visit',
'weeks': '28',
'investigations': [
'OGTT results (Gestational Diabetes screening)',
'Full Blood Count (FBC) — anaemia check',
'Anti-D immunoglobulin if Rh negative',
'Blood pressure',
'Fundal height',
'Urinalysis',
],
'advice': 'If GDM diagnosed: diet counselling, glucose monitoring. '
'Iron supplementation if Hb < 10.5 g/dL.',
},
{
'visit': 6,
'label': '31-Week Visit (Prior C/S)',
'weeks': '31',
'investigations': [
'Blood pressure',
'Fundal height',
'Fetal presentation',
'Review previous caesarean scar (if applicable)',
'Urinalysis',
],
'advice': 'Discuss birth plan for women with prior caesarean section. '
'Assess VBAC eligibility.',
},
{
'visit': 7,
'label': '34-Week Visit',
'weeks': '34',
'investigations': [
'Blood pressure',
'Fundal height',
'Fetal presentation',
'GBS swab (given for self-use at 36 weeks)',
'Anti-D if Rh negative (second dose)',
'Discuss induction of labour options',
],
'advice': 'Teach signs of labour, prepare hospital bag, '
'review birth plan, discuss breastfeeding.',
},
{
'visit': 8,
'label': '36-Week Visit',
'weeks': '36',
'investigations': [
'Blood pressure',
'Fundal height',
'Fetal presentation (Leopold's)',
'GBS swab result',
'Urinalysis',
'Fetal heart rate',
],
'advice': 'Confirm fetal head engagement, finalise birth plan, '
'review GBS status for intrapartum antibiotic prophylaxis.',
},
{
'visit': 9,
'label': '38-Week Visit',
'weeks': '38',
'investigations': [
'Blood pressure',
'Fundal height',
'Fetal presentation & station',
'Fetal heart rate',
'Urinalysis',
'Membrane sweep discussion',
],
'advice': 'Discuss membrane sweep, signs of labour, '
'when to go to hospital (contraction timing).',
},
{
'visit': 10,
'label': '40-Week Visit',
'weeks': '40',
'investigations': [
'Blood pressure',
'Fundal height',
'Fetal heart rate',
'Cardiotocography (CTG) if indicated',
'Urinalysis',
'Second membrane sweep offer',
],
'advice': 'Discuss induction of labour at 41 weeks if not delivered. '
'Monitor fetal movements closely.',
},
{
'visit': 11,
'label': '41-Week Visit',
'weeks': '41',
'investigations': [
'Blood pressure',
'CTG monitoring',
'Ultrasound: AFI & fetal wellbeing',
'Bishop score (cervical assessment)',
'Urinalysis',
],
'advice': 'Schedule induction of labour. Risk of stillbirth increases '
'after 41 weeks — discuss with doctor.',
},
];



// lib/features/prenatal/prenatal_visit_tile.dart

class PrenatalVisitTile extends StatelessWidget {
final Map<String, dynamic> visitData;
final VisitModel? savedVisit;

@override
Widget build(BuildContext context) {
return ExpansionTile(
leading: CircleAvatar(child: Text('${visitData['visit']}')),
title: Text(visitData['label']),
subtitle: Text('Week ${visitData['weeks']}'),
trailing: VisitStatusBadge(isDone: savedVisit?.isDone ?? false),
children: [
// Investigations list
...((visitData['investigations'] as List<String>).map(
(inv) => InvestigationInputRow(
testName: inv,
savedValue: savedVisit?.results
.firstWhereOrNull((r) => r.testName == inv)?.value,
onSave: (value, advice) { /* save to provider */ },
),
)),

// Notes field
NotesField(
initial: savedVisit?.notes,
onSave: (n) { /* save notes */ },
),

// Date booking
DatePickerRow(
label: 'Schedule Visit',
initial: savedVisit?.scheduledDate,
onPick: (d) { /* save date */ },
),

// Mark done / unmark
DoneToggleButton(
isDone: savedVisit?.isDone ?? false,
onToggle: (v) { /* toggle done */ },
),

// Advice banner
AdviceBanner(text: visitData['advice']),
],
);
}
}

━━━━━━━━━━━━━━━

5️⃣ BIRTH TAB

// lib/features/birth/birth_screen.dart

class BirthScreen extends StatefulWidget { ... }

// Sections:
// A) Birth Plan Checklist
const birthPlanItems = [
'Pain relief preference (epidural / gas / natural)',
'Skin-to-skin immediately after birth',
'Delayed cord clamping (≥ 1 minute)',
'Who cuts the cord',
'Preferred birthing position',
'Music / lighting preferences',
'Placenta management (physiological / active)',
'Vitamin K for baby',
'Breastfeeding immediately after birth',
'Support person present',
];

// B) Labour & Delivery Record
class LabourRecord {
DateTime? labourStartTime;
DateTime? deliveryTime;
String birthType; // 'Normal SVD' | 'C-Section' | 'Ventouse' | 'Forceps'
double babyWeightKg;
double babyLengthCm;
String sex; // 'Male' | 'Female' | 'Unknown'
String notes;
}

// C) APGAR Scoring Widget
// Score: Appearance
