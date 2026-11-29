import 'dart:io';
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_auth/firebase_auth.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_storage/firebase_storage.dart';
import 'package:image_picker/image_picker.dart';
import 'package:url_launcher/url_launcher.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  // ====== Firebase theke paoa 5ta man ekhane boshan ======
  await Firebase.initializeApp(
    options: const FirebaseOptions(
      apiKey: 'YOUR_API_KEY',
      appId: 'YOUR_APP_ID',
      messagingSenderId: 'YOUR_SENDER_ID',
      projectId: 'YOUR_PROJECT_ID',
      storageBucket: 'YOUR_STORAGE_BUCKET',
    ),
  );
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Chat',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(colorSchemeSeed: Colors.teal, useMaterial3: true),
      home: StreamBuilder<User?>(
        stream: FirebaseAuth.instance.authStateChanges(),
        builder: (context, snap) {
          if (snap.connectionState == ConnectionState.waiting) {
            return const Scaffold(
                body: Center(child: CircularProgressIndicator()));
          }
          return snap.hasData ? const UsersPage() : const LoginPage();
        },
      ),
    );
  }
}

class LoginPage extends StatefulWidget {
  const LoginPage({super.key});
  @override
  State<LoginPage> createState() => _LoginPageState();
}

class _LoginPageState extends State<LoginPage> {
  final email = TextEditingController();
  final pass = TextEditingController();
  bool busy = false;

  Future<void> go(bool register) async {
    setState(() => busy = true);
    try {
      final auth = FirebaseAuth.instance;
      if (register) {
        final cred = await auth.createUserWithEmailAndPassword(
            email: email.text.trim(), password: pass.text.trim());
        await FirebaseFirestore.instance
            .collection('users')
            .doc(cred.user!.uid)
            .set({'email': email.text.trim()});
      } else {
        await auth.signInWithEmailAndPassword(
            email: email.text.trim(), password: pass.text.trim());
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context)
            .showSnackBar(SnackBar(content: Text('$e')));
      }
    }
    if (mounted) setState(() => busy = false);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Padding(
        padding: const EdgeInsets.all(24),
        child: Center(
          child: SingleChildScrollView(
            child: Column(children: [
              const Icon(Icons.chat, size: 72, color: Colors.teal),
              const SizedBox(height: 24),
              TextField(
                  controller: email,
                  keyboardType: TextInputType.emailAddress,
                  decoration: const InputDecoration(
                      labelText: 'Email', border: OutlineInputBorder())),
              const SizedBox(height: 12),
              TextField(
                  controller: pass,
                  obscureText: true,
                  decoration: const InputDecoration(
                      labelText: 'Password (min 6)',
                      border: OutlineInputBorder())),
              const SizedBox(height: 20),
              if (busy)
                const CircularProgressIndicator()
              else ...[
                SizedBox(
                    width: double.infinity,
                    child: FilledButton(
                        onPressed: () => go(false),
                        child: const Text('Login'))),
                TextButton(
                    onPressed: () => go(true),
                    child: const Text('New account')),
              ],
            ]),
          ),
        ),
      ),
    );
  }
}

class UsersPage extends StatelessWidget {
  const UsersPage({super.key});
  @override
  Widget build(BuildContext context) {
    final me = FirebaseAuth.instance.currentUser!;
    return Scaffold(
      appBar: AppBar(title: const Text('Chats'), actions: [
        IconButton(
            icon: const Icon(Icons.logout),
            onPressed: () => FirebaseAuth.instance.signOut()),
      ]),
      body: StreamBuilder<QuerySnapshot<Map<String, dynamic>>>(
        stream: FirebaseFirestore.instance.collection('users').snapshots(),
        builder: (context, snap) {
          if (!snap.hasData) {
            return const Center(child: CircularProgressIndicator());
          }
          final docs = snap.data!.docs.where((d) => d.id != me.uid).toList();
          if (docs.isEmpty) {
            return const Center(child: Text('Kono user nei'));
          }
          return ListView(
            children: docs
                .map((d) => ListTile(
                      leading: const CircleAvatar(child: Icon(Icons.person)),
                      title: Text(d['email'] ?? ''),
                      onTap: () => Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (_) => ChatPage(
                                  otherUid: d.id,
                                  otherEmail: d['email'] ?? ''))),
                    ))
                .toList(),
          );
        },
      ),
    );
  }
}

class ChatPage extends StatefulWidget {
  final String otherUid;
  final String otherEmail;
  const ChatPage({super.key, required this.otherUid, required this.otherEmail});
  @override
  State<ChatPage> createState() => _ChatPageState();
}

class _ChatPageState extends State<ChatPage> {
  final c = TextEditingController();
  final me = FirebaseAuth.instance.currentUser!;
  bool uploading = false;

  String get chatId {
    final l = [me.uid, widget.otherUid]..sort();
    return l.join('_');
  }

  CollectionReference<Map<String, dynamic>> get col => FirebaseFirestore
      .instance
      .collection('chats')
      .doc(chatId)
      .collection('messages');

  Future<void> sendText() async {
    final t = c.text.trim();
    if (t.isEmpty) return;
    c.clear();
    await col.add({
      'from': me.uid,
      'type': 'text',
      'text': t,
      'time': FieldValue.serverTimestamp(),
    });
  }

  Future<void> sendMedia(bool video) async {
    final picker = ImagePicker();
    final x = video
        ? await picker.pickVideo(source: ImageSource.gallery)
        : await picker.pickImage(
            source: ImageSource.gallery, imageQuality: 70);
    if (x == null) return;
    setState(() => uploading = true);
    try {
      final ref = FirebaseStorage.instance.ref(
          'media/$chatId/${DateTime.now().millisecondsSinceEpoch}_${x.name}');
      await ref.putFile(File(x.path));
      final url = await ref.getDownloadURL();
      await col.add({
        'from': me.uid,
        'type': video ? 'video' : 'image',
        'url': url,
        'time': FieldValue.serverTimestamp(),
      });
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context)
            .showSnackBar(SnackBar(content: Text('Upload hoyni: $e')));
      }
    }
    if (mounted) setState(() => uploading = false);
  }

  Widget bubble(Map<String, dynamic> m) {
    final mine = m['from'] == me.uid;
    Widget child;
    if (m['type'] == 'image') {
      child = Image.network(m['url'], width: 220, fit: BoxFit.cover);
    } else if (m['type'] == 'video') {
      child = InkWell(
        onTap: () => launchUrl(Uri.parse(m['url']),
            mode: LaunchMode.externalApplication),
        child: const Padding(
          padding: EdgeInsets.all(12),
          child: Row(mainAxisSize: MainAxisSize.min, children: [
            Icon(Icons.play_circle_fill, size: 32),
            SizedBox(width: 8),
            Text('Video chalan'),
          ]),
        ),
      );
    } else {
      child = Padding(
          padding: const EdgeInsets.all(10), child: Text(m['text'] ?? ''));
    }
    return Align(
      alignment: mine ? Alignment.centerRight : Alignment.centerLeft,
      child: Container(
        margin: const EdgeInsets.symmetric(vertical: 3, horizontal: 8),
        decoration: BoxDecoration(
          color: mine ? Colors.teal.shade100 : Colors.grey.shade200,
          borderRadius: BorderRadius.circular(12),
        ),
        clipBehavior: Clip.antiAlias,
        child: child,
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(widget.otherEmail)),
      body: Column(children: [
        Expanded(
          child: StreamBuilder<QuerySnapshot<Map<String, dynamic>>>(
            stream: col.orderBy('time', descending: true).snapshots(),
            builder: (context, snap) {
              if (!snap.hasData) {
                return const Center(child: CircularProgressIndicator());
              }
              final docs = snap.data!.docs;
              return ListView.builder(
                reverse: true,
                itemCount: docs.length,
                itemBuilder: (_, i) => bubble(docs[i].data()),
              );
            },
          ),
        ),
        if (uploading) const LinearProgressIndicator(),
        SafeArea(
          child: Row(children: [
            PopupMenuButton<bool>(
              icon: const Icon(Icons.attach_file),
              onSelected: sendMedia,
              itemBuilder: (_) => const [
                PopupMenuItem(value: false, child: Text('Chhobi')),
                PopupMenuItem(value: true, child: Text('Video')),
              ],
            ),
            Expanded(
                child: TextField(
                    controller: c,
                    decoration: const InputDecoration(
                        hintText: 'Message likhun...',
                        border: InputBorder.none))),
            IconButton(
                icon: const Icon(Icons.send, color: Colors.teal),
                onPressed: sendText),
          ]),
        ),
      ]),
    );
  }
}
