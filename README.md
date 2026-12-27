import 'dart:async';
import 'dart:math';
import 'package:flutter/material.dart';
import 'package:flutter_localizations/flutter_localizations.dart';
import 'package:google_fonts/google_fonts.dart';
import 'package:path/path.dart';
import 'package:sqflite/sqflite.dart';

// ============================================================================
// نقطة التشغيل الرئيسية للتطبيق (Main Entry Point)
// ============================================================================
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await DatabaseHelper.instance.database;
  runApp(const MahfazatiApp());
}

class MahfazatiApp extends StatelessWidget {
  const MahfazatiApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'محفظتي - My Wallet',
      debugShowCheckedModeBanner: false,
      theme: AppTheme.lightTheme,
      darkTheme: AppTheme.darkTheme,
      themeMode: ThemeMode.light,
      locale: const Locale('ar', 'SA'),
      supportedLocales: const [
        Locale('ar', 'SA'),
        Locale('en', 'US'),
      ],
      localizationsDelegates: const [
        GlobalMaterialLocalizations.delegate,
        GlobalWidgetsLocalizations.delegate,
        GlobalCupertinoLocalizations.delegate,
      ],
      home: const SplashScreen(
        nextScreen: MainShellPlaceholder(),
      ),
    );
  }
}

// ============================================================================
// 1. الهوية البصرية والألوان الإسلامية (Islamic Design Identity)
// ============================================================================
class AppColors {
  static const Color emeraldPrimary = Color(0xFF0B5D4B); // الأخضر الزمردي
  static const Color emeraldDark = Color(0xFF063B2F);    // الأخضر الداكن
  static const Color antiqueGold = Color(0xFFC5A059);    // الذهبي المعتّق
  static const Color navyBlue = Color(0xFF14213D);       // الأزرق الكحلي
  static const Color ivoryBg = Color(0xFFF9F7F2);        // العاجي المريح للعين
  static const Color heritageBrown = Color(0xFF5C4033);  // البني التراثي
  static const Color cardLight = Colors.white;
  static const Color darkBg = Color(0xFF0E1624);
  static const Color darkCard = Color(0xFF182438);
  static const Color profitGreen = Color(0xFF1E8449);
  static const Color lossRed = Color(0xFFC0392B);
}

class AppTheme {
  static ThemeData get lightTheme {
    return ThemeData(
      useMaterial3: true,
      brightness: Brightness.light,
      scaffoldBackgroundColor: AppColors.ivoryBg,
      primaryColor: AppColors.emeraldPrimary,
      colorScheme: ColorScheme.fromSeed(
        seedColor: AppColors.emeraldPrimary,
        primary: AppColors.emeraldPrimary,
        secondary: AppColors.antiqueGold,
        surface: AppColors.cardLight,
      ),
      textTheme: GoogleFonts.cairoTextTheme().apply(
        bodyColor: AppColors.navyBlue,
        displayColor: AppColors.navyBlue,
      ),
      appBarTheme: AppBarTheme(
        backgroundColor: AppColors.emeraldPrimary,
        foregroundColor: Colors.white,
        centerTitle: true,
        elevation: 0,
        titleTextStyle: GoogleFonts.cairo(
          fontSize: 20,
          fontWeight: FontWeight.bold,
          color: Colors.white,
        ),
      ),
      cardTheme: CardTheme(
        color: AppColors.cardLight,
        elevation: 2,
        shadowColor: AppColors.emeraldPrimary.withOpacity(0.1),
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(16),
          side: BorderSide(color: AppColors.antiqueGold.withOpacity(0.35), width: 1),
        ),
      ),
      floatingActionButtonTheme: const FloatingActionButtonThemeData(
        backgroundColor: AppColors.emeraldPrimary,
        foregroundColor: AppColors.antiqueGold,
      ),
    );
  }

  static ThemeData get darkTheme {
    return ThemeData(
      useMaterial3: true,
      brightness: Brightness.dark,
      scaffoldBackgroundColor: AppColors.darkBg,
      primaryColor: AppColors.emeraldPrimary,
      colorScheme: ColorScheme.fromSeed(
        brightness: Brightness.dark,
        seedColor: AppColors.emeraldPrimary,
        primary: AppColors.emeraldPrimary,
        secondary: AppColors.antiqueGold,
        surface: AppColors.darkCard,
      ),
      textTheme: GoogleFonts.cairoTextTheme(ThemeData.dark().textTheme).apply(
        bodyColor: Colors.white,
        displayColor: Colors.white,
      ),
      appBarTheme: AppBarTheme(
        backgroundColor: AppColors.navyBlue,
        foregroundColor: AppColors.antiqueGold,
        centerTitle: true,
        elevation: 0,
        titleTextStyle: GoogleFonts.cairo(
          fontSize: 20,
          fontWeight: FontWeight.bold,
          color: AppColors.antiqueGold,
        ),
      ),
      cardTheme: CardTheme(
        color: AppColors.darkCard,
        elevation: 2,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(16),
          side: BorderSide(color: AppColors.antiqueGold.withOpacity(0.25), width: 1),
        ),
      ),
    );
  }
}

// ============================================================================
// 2. نماذج البيانات الأساسية للتطبيق (Data Models)
// ============================================================================
class FinancialAccount {
  final int? id;
  final String name;
  final String type; // 'cash', 'bank', 'ewallet'
  final double balance;
  final String currency;

  FinancialAccount({
    this.id,
    required this.name,
    required this.type,
    required this.balance,
    required this.currency,
  });

  Map<String, dynamic> toMap() => {
        'id': id,
        'name': name,
        'type': type,
        'balance': balance,
        'currency': currency,
      };

  factory FinancialAccount.fromMap(Map<String, dynamic> map) => FinancialAccount(
        id: map['id'],
        name: map['name'],
        type: map['type'],
        balance: map['balance'],
        currency: map['currency'],
      );
}

class FinancialTransaction {
  final int? id;
  final String title;
  final double amount;
  final String currency;
  final String type; // 'income' | 'expense' | 'transfer'
  final String category;
  final int? accountId;
  final DateTime date;
  final String? notes;

  FinancialTransaction({
    this.id,
    required this.title,
    required this.amount,
    required this.currency,
    required this.type,
    required this.category,
    this.accountId,
    required this.date,
    this.notes,
  });

  Map<String, dynamic> toMap() => {
        'id': id,
        'title': title,
        'amount': amount,
        'currency': currency,
        'type': type,
        'category': category,
        'accountId': accountId,
        'date': date.toIso8601String(),
        'notes': notes,
      };

  factory FinancialTransaction.fromMap(Map<String, dynamic> map) => FinancialTransaction(
        id: map['id'],
        title: map['title'],
        amount: map['amount'],
        currency: map['currency'],
        type: map['type'],
        category: map['category'],
        accountId: map['accountId'],
        date: DateTime.parse(map['date']),
        notes: map['notes'],
      );
}

class FinancialAsset {
  final int? id;
  final String name;
  final String category;
  final double quantity;
  final double acquisitionCost;
  final double estimatedValue;
  final String currency;
  final DateTime date;
  final String? notes;

  FinancialAsset({
    this.id,
    required this.name,
    required this.category,
    this.quantity = 1.0,
    required this.acquisitionCost,
    required this.estimatedValue,
    required this.currency,
    required this.date,
    this.notes,
  });

  double get unrealizedGainLoss => estimatedValue - acquisitionCost;

  Map<String, dynamic> toMap() => {
        'id': id,
        'name': name,
        'category': category,
        'quantity': quantity,
        'acquisitionCost': acquisitionCost,
        'estimatedValue': estimatedValue,
        'currency': currency,
        'date': date.toIso8601String(),
        'notes': notes,
      };

  factory FinancialAsset.fromMap(Map<String, dynamic> map) => FinancialAsset(
        id: map['id'],
        name: map['name'],
        category: map['category'],
        quantity: map['quantity'] ?? 1.0,
        acquisitionCost: map['acquisitionCost'] ?? 0.0,
        estimatedValue: map['estimatedValue'],
        currency: map['currency'],
        date: DateTime.parse(map['date']),
        notes: map['notes'],
      );
}

class DebtRecord {
  final int? id;
  final String personName;
  final String type; // 'payable' | 'receivable'
  final double totalAmount;
  final double paidAmount;
  final String currency;
  final DateTime dueDate;
  final String? notes;

  DebtRecord({
    this.id,
    required this.personName,
    required this.type,
    required this.totalAmount,
    this.paidAmount = 0.0,
    required this.currency,
    required this.dueDate,
    this.notes,
  });

  double get remainingAmount => (totalAmount - paidAmount).clamp(0, double.infinity);

  Map<String, dynamic> toMap() => {
        'id': id,
        'personName': personName,
        'type': type,
        'totalAmount': totalAmount,
        'paidAmount': paidAmount,
        'currency': currency,
        'dueDate': dueDate.toIso8601String(),
        'notes': notes,
      };

  factory DebtRecord.fromMap(Map<String, dynamic> map) => DebtRecord(
        id: map['id'],
        personName: map['personName'],
        type: map['type'],
        totalAmount: map['totalAmount'],
        paidAmount: map['paidAmount'] ?? 0.0,
        currency: map['currency'],
        dueDate: DateTime.parse(map['dueDate']),
        notes: map['notes'],
      );
}

class FinancialProject {
  final int? id;
  final String name;
  final String description;
  final double targetAmount;
  final double currentBalance;
  final DateTime startDate;
  final DateTime endDate;
  final String currency;
