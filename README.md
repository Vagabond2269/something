# Git хамтын ажиллагааны мини лаборатори (71–84)

## Зорилго

Багийнхан нэг жижиг өөрчлөлт дээр салбар үүсгэх, commit-уудыг цэгцлэх, өөрчлөлтөө буцаах, хувилбарыг tag-аар тэмдэглэх аргыг туршина. Командыг өөрсдөө ажиллуулаад үр дүнгээ доорх шалгах хуудсаар баталгаажуулна.

## 20 минутын хуваарь

| Хугацаа | Ажил |
|---|---|
| 0–2 мин | Багийн 4 гишүүн үүргээ хуваарилна |
| 2–12 мин | Доорх жижиг лабораторийн гол алхмуудыг хамт туршина |
| 12–17 мин | Гишүүн бүр өөрийн сэдвийг 1–2 минутад тайлбарлаж, нэг командын үр дүн харуулна |
| 17–20 мин | Шалгах хуудсыг бөглөж, асуултад хариулна |

**Үүргийн санал:** 1-р гишүүн 71–73, 2-р гишүүн 74–78, 3-р гишүүн 79–81, 4-р гишүүн 82–84-р сэдвийг тайлбарлана. Хүн бүр дор хаяж нэг командыг өөрөө ажиллуулна.

## Сэдвүүдийн товч тайлбар

**71. Pull request дотоод ба гадаад.** Дотоод PR нь нэг репогийн салбараас нөгөө салбар руу өөрчлөлт санал болгоно. Гадаад PR-д ихэвчлэн эх репог fork хийгээд өөрийн fork-ийн салбараас эх репогийн салбар руу санал нээнэ. Энгийн урсгал: салбар үүсгэх → commit хийх → push хийх → GitHub дээр base ба compare салбарыг сонгон PR нээх → review → merge.

**72. Semantic Versioning.** Хувилбарыг MAJOR.MINOR.PATCH хэлбэрээр тэмдэглэнэ: нийцгүй том өөрчлөлт, шинэ боломж, засвар. Урьдчилсан хувилбарт -alpha.1, -beta.1, -rc.1 зэрэг дагавар хэрэглэнэ. Жишээ: v1.4.0-rc.1.

**73. Git tag.** Тодорхой commit-ийг хувилбарын нэрээр тэмдэглэнэ. Команд: git tag -a v1.0.0 -m "Release 1.0.0"; харахдаа git tag эсвэл git show v1.0.0; алсад илгээхдээ git push origin v1.0.0.

**74. Түүхийг цэвэр байлгах.** Утгатай, жижиг commit; тогтмол git status, git diff; түүх харахдаа git log --oneline --graph --decorate --all. Хувийн салбар дээр commit-уудыг цэгцэлж болно. Бусад хүн ашиглаж буй нийтлэг салбарын түүхийг хүчээр өөрчлөхгүй.

**75. Squash merge.** Нэг PR-ийн олон commit-ийг үндсэн салбарт нэг commit болгон оруулна. Үндсэн салбарын түүх товч, уншихад амар болно. GitHub дээр PR-ийн merge цэснээс **Squash and merge** сонгоно.

**76. Rebase.** Салбарын commit-уудыг шинэ base дээр дахин тоглуулна. Түүхийг шулуун болгох давуу талтай; conflict шийдэх шаардлага гарч болох ба commit SHA өөрчлөгдөнө. Хуваалцсан салбар дээр rebase хийхээс зайлсхий.

**77–78. Rebase ба conflict.** git rebase BASE үед ижил мөр өөрчлөгдвөл conflict гарч болно. Файлыг засаж тэмдэглэгээг арилгаад git add FILE → git rebase --continue. Болих бол git rebase --abort.

**79. Cherry-pick.** Өөр салбарын нэг commit-ийг одоогийн салбарт сонгон авч хэрэглэнэ: git cherry-pick SHA. Зөрчил гарвал файлаа засаж add хийгээд continue; бүрэн цуцлахдаа git cherry-pick --abort.

**80. GitHub дээрх Squash Merge.** PR-ээ нээгээд **Squash and merge** сонгоно. Энэ нь PR-ийн олон commit-ийн өөрчлөлтийг base салбарт нэг commit болгож оруулна. Дараа нь нэгтгэсэн commit-ийн тайлбарыг шалга.

**81. Interactive rebase.** Салбарын сүүлийн commit-уудыг нэгтгэх, дарааллыг өөрчлөхөд хэрэглэнэ: git rebase -i HEAD~2. Нээгдсэн жагсаалтад дараагийн commit-ийн pick-ийг squash эсвэл fixup болгоод хадгална. Дараа нь log-оо шалгана; бусадтай хуваалцсан commit-уудыг ингэж дахин бичихгүй.

**82. .gitignore.** Тодорхой файл, хавтсыг Git-ийн шинэ өөрчлөлт гэж тооцохгүй болгоно. Жишээ: *.log, .env, build/. Аль хэдийн track хийсэн файлыг ignore дүрэм дангаараа хасахгүй; шаардлагатай бол git rm --cached FILE хэрэглэнэ.

**83. Stash.** Commit хийгээгүй ажлыг түр хадгална: git stash push -u -m "түр хадгалсан ажил", жагсаалт git stash list, буцаах git stash pop (буцаагаад жагсаалтаас авна) эсвэл git stash apply (жагсаалтад үлдээнэ).

**84. Revert.** Өмнөх commit-ийн өөрчлөлтийг эсрэг шинэ commit үүсгэн буцаана: git revert SHA. Хуваалцсан түүхийг устгахгүй тул нийтлэг салбар дээр буцаалт хийхэд тохиромжтой.

## Богино лаборатори

### 1. Rebase conflict үүсгэж шийдэх (77–78)

Эхлээд репогоо clone хийгээд something хавтас руу орно. Салбаруудыг зөвхөн локалд туршина.

~~~bash
git clone https://github.com/Vagabond2269/something.git
cd something
git switch -c lab/base
~~~

Текст засварлагчаар conflict.txt үүсгээд Төлөв: эхлэл гэж бичнэ. Дараа нь:

~~~bash
git add conflict.txt
git commit -m "Add base status"
git switch -c lab/feature
~~~

conflict.txt доторх мөрийг Төлөв: feature болгож хадгалаад commit хийнэ. Мөн feature-note.txt үүсгэн нэг өгүүлбэр бичиж, тусдаа commit хийнэ.

~~~bash
git add conflict.txt
git commit -m "Update status in feature"
git add feature-note.txt
git commit -m "Add feature note"
git switch lab/base
~~~

conflict.txt-ийн мөрийг Төлөв: base шинэчлэлт болгож тусдаа commit хийгээд feature салбарт буцаж rebase хийнэ.

~~~bash
git add conflict.txt
git commit -m "Update base status"
git switch lab/feature
git rebase lab/base
~~~

Conflict гарвал conflict.txt-ийг нээгээд <<<<<<<, =======, >>>>>>> тэмдэглэгээг арилгаж, үлдээх эцсийн мөрөө сонгоно. Дараа нь:

~~~bash
git add conflict.txt
git rebase --continue
git status
git log --oneline --graph --all
~~~

Туршилтыг цуцалж эхнээс нь хийх хэрэг гарвал rebase явж байх үед git rebase --abort.

### 2. Хоёр commit-ийг нэгтгэх (75, 81)

Rebase амжилттай дууссаны дараа feature салбарын сүүлийн хоёр commit-ийг интерактив rebase-аар нэг болгоно. squash сонголт нь commit message-үүдийг нэгтгэх боломж өгнө.

~~~bash
git rebase -i HEAD~2
git log --oneline --graph
~~~

### 3. Ignore, stash, cherry-pick, revert, tag (73, 79, 82–84)

Эхлээд .gitignore-ийн дүрмийг шалгана. Энэ репод *.tmp болон *.log файлууд ignore хийгдсэн.

~~~bash
echo test > sample.tmp
echo log > debug.log
git status --short --ignored
~~~

Дараа нь lab/feature дээр хянагдаж буй feature-note.txt-д түр мөр нэмээд, stash-demo.txt үүсгэн stash туршина. -u нь untracked файлыг хамт хадгална.

~~~bash
echo түр мөр >> feature-note.txt
echo түр файл > stash-demo.txt
git stash push -u -m "түр хадгалсан ажил"
git stash list
git stash pop
git status --short
git restore feature-note.txt
git clean -f -- stash-demo.txt
git clean -fx -- sample.tmp debug.log
~~~

Cherry-pick туршилт: lab/base дээр cherry-demo.txt нэмээд commit хийнэ. Commit-ийн SHA-г git log -1 --oneline-оос авч, lab/feature дээр шилжээд командыг ажиллуул.

~~~bash
git switch lab/base
# cherry-demo.txt үүсгээд commit хийнэ
git log -1 --oneline
git switch lab/feature
git cherry-pick SHA
~~~

Дараа нь feature дээр гарсан cherry-pick commit-ийн SHA-г log-оос олж git revert SHA ажиллуул. Хувилбарын tag үүсгээд шалга:

~~~bash
git tag -a v0.1.0-rc.1 -m "Сургалтын урьдчилсан хувилбар"
git show v0.1.0-rc.1
~~~

### 4. Pull request ба GitHub Squash Merge (71, 75, 80)

Нэг репогийн хоёр салбарын жишээнд lab/base-ийг target, lab/feature-ийг compare болгоно. GitHub дээр үзүүлэхээр сонговол хоёр салбарыг push хийгээд PR нээнэ. PR-ийн merge цэснээс **Squash and merge** сонголтыг харуул. Бусдын нийтлэг салбар руу merge хийхээс өмнө багштай шалгуул.

Гадаад PR-ийн жишээнд эх репог fork хийнэ; өөрийн fork-д feature салбараа push хийгээд, эх репогийн target салбар руу PR нээнэ. Зөвхөн туршилтын салбаруудыг ашиглаарай.

## Багшид үзүүлэх шалгах хуудас

- [ ] Дотоод PR ба fork-оос нээсэн PR-ийн ялгааг тайлбарлав.
- [ ] v1.4.0-rc.1 жишээг тайлбарлаж, annotated tag үүсгэж харуулав.
- [ ] Rebase conflict шийдэж --continue болон --abort-ийн зориулалтыг хэлэв.
- [ ] Хоёр commit-ийг interactive rebase-аар нэг болгож, squash merge-тэй ялгааг тайлбарлав.
- [ ] Cherry-pick, .gitignore, stash, revert-ийг тус бүр команд эсвэл үр дүнгээр үзүүлэв.
- [ ] Багийн гишүүн бүр ямар алхам хийснээ нэрлэж тайлбарлав.

**Тэмдэглэл:** Rebase болон squash нь commit SHA-г өөрчилж болно. Хуваалцсан салбарын түүхийг хүчээр дахин бичихгүй.