# Combined Project Code

This file combines the previously shared `QbmsWorkspace.tsx` source with the newly shared source-code snippets.

---

# 1. QbmsWorkspace.tsx

**Original uploaded filename:** `Pasted text(3).txt`

```tsx
import React, { useEffect, useMemo, useState } from 'react';
import {
  AlertCircle,
  ArrowDown,
  ArrowUp,
  BookOpen,
  CheckCircle2,
  ClipboardCheck,
  Edit3,
  FileText,
  Lock,
  Plus,
  Printer,
  Search,
  Trash2,
  Users,
  X,
} from 'lucide-react';
import { INSTITUTION_META } from '../data/institutionalData';
import type {
  AuthenticatedUser,
  CourseInfo,
  DifficultyLevel,
  QuestionItem,
  QuestionPaper,
  QuestionType,
  ReviewStatus,
  StudentRecord,
} from '../types/qbms';
import {
  calculatePaperTotalMarks,
  filterQuestions,
  getAccessibleCourses,
  getAccessiblePapers,
  getAccessibleQuestions,
  isFacultyUserScoped,
  validateQuestionInput,
  type ValidationErrors,
} from '../utils/qbmsLogic';

interface QbmsWorkspaceProps {
  user: AuthenticatedUser | null;
  courses: CourseInfo[];
  questions: QuestionItem[];
  papers: QuestionPaper[];
  students: StudentRecord[];
  practicedIds: string[];
  initialCourseFilter: string;
  onCourseFilterChange: (courseCode: string) => void;
  onGoToLogin: () => void;
  onAddQuestion: (q: QuestionItem) => void;
  onUpdateQuestion: (q: QuestionItem) => void;
  onDeleteQuestion: (id: string) => void;
  onReviewQuestion: (id: string, status: ReviewStatus, note: string) => void;
  onSavePaper: (paper: QuestionPaper) => void;
  onMarkPracticed: (id: string) => void;
  onToggleStudentStatus: (rollNo: string) => void;
  onAddUnitToCourse: (courseCode: string, unitName: string) => void;
}

export const QbmsWorkspace: React.FC<QbmsWorkspaceProps> = ({
  user,
  courses,
  questions,
  papers,
  students,
  practicedIds,
  initialCourseFilter,
  onCourseFilterChange,
  onGoToLogin,
  onAddQuestion,
  onUpdateQuestion,
  onDeleteQuestion,
  onReviewQuestion,
  onSavePaper,
  onMarkPracticed,
  onToggleStudentStatus,
  onAddUnitToCourse,
}) => {
  const [activeTab, setActiveTab] = useState<'bank' | 'review' | 'paper' | 'admin'>('bank');
  const [search, setSearch] = useState('');
  const [difficultyFilter, setDifficultyFilter] = useState<DifficultyLevel | 'ALL'>('ALL');
  const [typeFilter, setTypeFilter] = useState<QuestionType | 'ALL'>('ALL');
  const [reviewFilter, setReviewFilter] = useState<ReviewStatus | 'ALL'>('ALL');
  const [reviewDraftNotes, setReviewDraftNotes] = useState<Record<string, string>>({});

  // Student practice state
  const [revealedIds, setRevealedIds] = useState<Record<string, boolean>>({});
  const [selectedMcqAnswers, setSelectedMcqAnswers] = useState<Record<string, string>>({});
  const [statusNotice, setStatusNotice] = useState<string | null>(null);

  const isFacultyScoped = isFacultyUserScoped(user);

  const visibleCourses = useMemo(
    () => getAccessibleCourses(courses, user),
    [courses, user]
  );

  const visibleQuestions = useMemo(
    () => getAccessibleQuestions(questions, courses, user),
    [questions, courses, user]
  );

  const visiblePapers = useMemo(
    () => getAccessiblePapers(papers, courses, user),
    [papers, courses, user]
  );

  const defaultScopedCourse = visibleCourses[0]?.code || courses[0]?.code || 'CSEL202';
  const effectiveCourseFilter = isFacultyScoped ? defaultScopedCourse : initialCourseFilter;

  // Faculty Add/Edit Question Modal state
  const [editingQuestion, setEditingQuestion] = useState<QuestionItem | null>(null);
  const [formOpen, setFormOpen] = useState(false);
  const [qCourse, setQCourse] = useState(defaultScopedCourse);
  const [qUnit, setQUnit] = useState(visibleCourses[0]?.units[0] || courses[0]?.units[0] || '');
  const [qTopic, setQTopic] = useState('');
  const [qText, setQText] = useState('');
  const [qType, setQType] = useState<QuestionType>('Short Answer');
  const [qDiff, setQDiff] = useState<DifficultyLevel>('Medium');
  const [qMarks, setQMarks] = useState<number>(5);
  const [qOptionsText, setQOptionsText] = useState('');
  const [qAnswer, setQAnswer] = useState('');
  const [formErrors, setFormErrors] = useState<ValidationErrors>({});

  // Question Paper Builder state
  const [paperTitle, setPaperTitle] = useState('II B.Tech I Sem Mid-Term Examination');
  const [paperCourse, setPaperCourse] = useState(defaultScopedCourse);
  const [paperDate, setPaperDate] = useState('2026-10-28');
  const [paperDuration, setPaperDuration] = useState('90 Minutes');
  const [paperInstructions, setPaperInstructions] = useState(
    'Answer all questions cleanly. Figures to the right indicate full marks.'
  );
  const [paperQuestionIds, setPaperQuestionIds] = useState<string[]>(() => {
    const initialIds = visibleQuestions
      .filter((q) => !isFacultyScoped || q.courseCode === defaultScopedCourse)
      .slice(0, 2)
      .map((q) => q.id);
    return initialIds;
  });
  const [previewPaperOpen, setPreviewPaperOpen] = useState(false);

  // Admin / Unit management state
  const [newUnitCourse, setNewUnitCourse] = useState(defaultScopedCourse);
  const [newUnitName, setNewUnitName] = useState('');
  const [adminStudentSearch, setAdminStudentSearch] = useState('');

  useEffect(() => {
    const allowedCodes = new Set(visibleCourses.map((c) => c.code));
    if (!allowedCodes.has(paperCourse)) {
      setPaperCourse(defaultScopedCourse);
    }
    if (!allowedCodes.has(newUnitCourse)) {
      setNewUnitCourse(defaultScopedCourse);
    }
    if (!allowedCodes.has(qCourse)) {
      const targetCourse = visibleCourses[0] || courses[0];
      if (targetCourse) {
        setQCourse(targetCourse.code);
        setQUnit(targetCourse.units[0] || '');
      }
    }
    if (isFacultyScoped && initialCourseFilter !== defaultScopedCourse) {
      onCourseFilterChange(defaultScopedCourse);
    }
  }, [
    user?.id,
    user?.role,
    user?.courseCode,
    isFacultyScoped,
    defaultScopedCourse,
    visibleCourses,
    courses,
    paperCourse,
    newUnitCourse,
    qCourse,
    initialCourseFilter,
    onCourseFilterChange,
  ]);

  useEffect(() => {
    const allowedQuestionIds = new Set(visibleQuestions.map((q) => q.id));
    setPaperQuestionIds((prev) => {
      const retained = prev.filter((id) => allowedQuestionIds.has(id));
      if (retained.length === prev.length && retained.length > 0) {
        return prev;
      }
      if (isFacultyScoped && retained.length === 0) {
        return visibleQuestions.slice(0, 2).map((q) => q.id);
      }
      return retained;
    });
  }, [user?.id, user?.role, user?.courseCode, isFacultyScoped, visibleQuestions]);

  const canManageQuestions = user?.role === 'faculty' || user?.role === 'admin';
  const canReview = user?.role === 'reviewer';
  const canManageAdmin = user?.role === 'admin';

  const effectiveTab =
    activeTab === 'review' && !canReview
      ? 'bank'
      : (activeTab === 'paper' || activeTab === 'admin') && !canManageQuestions
        ? 'bank'
        : activeTab;

  const reviewStats = useMemo(() => {
    let approved = 0;
    let pending = 0;
    let revision = 0;
    for (const q of visibleQuestions) {
      const st = q.reviewStatus ?? 'Pending Review';
      if (st === 'Approved') approved += 1;
      else if (st === 'Needs Revision') revision += 1;
      else pending += 1;
    }
    return { approved, pending, revision };
  }, [visibleQuestions]);

  const courseMap = useMemo(
    () => new Map(visibleCourses.map((c) => [c.code, c])),
    [visibleCourses]
  );

  const filteredQuestions = useMemo(
    () =>
      filterQuestions(visibleQuestions, {
        search,
        courseCode: effectiveCourseFilter,
        difficulty: difficultyFilter,
        questionType: typeFilter,
      }),
    [visibleQuestions, search, effectiveCourseFilter, difficultyFilter, typeFilter]
  );

  const paperQuestions = useMemo(
    () =>
      paperQuestionIds
        .map((id) => visibleQuestions.find((q) => q.id === id))
        .filter((q): q is QuestionItem => Boolean(q)),
    [paperQuestionIds, visibleQuestions]
  );

  const paperTotalMarks = useMemo(
    () => calculatePaperTotalMarks(paperQuestionIds, visibleQuestions),
    [paperQuestionIds, visibleQuestions]
  );

  const openNewQuestionForm = () => {
    const defaultCourse =
      effectiveCourseFilter !== 'ALL' ? effectiveCourseFilter : defaultScopedCourse;
    const matchedCourse = courseMap.get(defaultCourse) || visibleCourses[0] || courses[0];
    setEditingQuestion(null);
    setQCourse(matchedCourse.code);
    setQUnit(matchedCourse.units[0] || '');
    setQTopic('');
    setQText('');
    setQType('Short Answer');
    setQDiff('Medium');
    setQMarks(5);
    setQOptionsText('');
    setQAnswer('');
    setFormErrors({});
    setFormOpen(true);
  };

  const openEditQuestionForm = (q: QuestionItem) => {
    setEditingQuestion(q);
    setQCourse(q.courseCode);
    setQUnit(q.unit);
    setQTopic(q.topic);
    setQText(q.questionText);
    setQType(q.questionType);
    setQDiff(q.difficulty);
    setQMarks(q.marks);
    setQOptionsText(q.options ? q.options.join('\n') : '');
    setQAnswer(q.answer);
    setFormErrors({});
    setFormOpen(true);
  };

  const handleSaveQuestion = (event: React.FormEvent) => {
    event.preventDefault();
    const errors = validateQuestionInput({
      courseCode: qCourse,
      unit: qUnit,
      topic: qTopic,
      questionText: qText,
      questionType: qType,
      difficulty: qDiff,
      marks: qMarks,
      optionsText: qOptionsText,
      answer: qAnswer,
    });

    if (Object.keys(errors).length > 0) {
      setFormErrors(errors);
      return;
    }

    const parsedOptions =
      qType === 'MCQ'
        ? qOptionsText
            .split('\n')
            .map((line) => line.trim())
            .filter(Boolean)
        : undefined;

    if (editingQuestion) {
      const nextReviewStatus: ReviewStatus =
        user?.role === 'admin'
          ? editingQuestion.reviewStatus ?? 'Pending Review'
          : 'Pending Review';
      onUpdateQuestion({
        ...editingQuestion,
        courseCode: qCourse,
        unit: qUnit.trim(),
        topic: qTopic.trim(),
        questionText: qText.trim(),
        questionType: qType,
        difficulty: qDiff,
        marks: qMarks,
        options: parsedOptions,
        answer: qAnswer.trim(),
        reviewStatus: nextReviewStatus,
      });
      setStatusNotice(
        user?.role === 'admin'
          ? `Updated question ${editingQuestion.id} in ${qCourse}.`
          : `Updated question ${editingQuestion.id} in ${qCourse} (Pending Reviewer approval before students can view it).`
      );
    } else {
      const nextId = `Q-${Math.floor(200 + Math.random() * 799)}`;
      onAddQuestion({
        id: nextId,
        courseCode: qCourse,
        unit: qUnit.trim(),
        topic: qTopic.trim(),
        questionText: qText.trim(),
        questionType: qType,
        difficulty: qDiff,
        marks: qMarks,
        options: parsedOptions,
        answer: qAnswer.trim(),
        createdBy: user?.name || 'Faculty',
        createdAt: new Date().toISOString().slice(0, 10),
        reviewStatus: 'Pending Review',
      });
      setStatusNotice(
        `Added new question ${nextId} to ${qCourse} (Pending Reviewer approval — hidden from students until approved).`
      );
    }

    setFormOpen(false);
    setEditingQuestion(null);
  };

  const togglePaperSelection = (id: string) => {
    setPaperQuestionIds((prev) =>
      prev.includes(id) ? prev.filter((item) => item !== id) : [...prev, id]
    );
  };

  const movePaperQuestion = (index: number, direction: -1 | 1) => {
    const target = index + direction;
    if (target < 0 || target >= paperQuestionIds.length) return;
    const copy = [...paperQuestionIds];
    const [moved] = copy.splice(index, 1);
    copy.splice(target, 0, moved);
    setPaperQuestionIds(copy);
  };

  const handleSaveCurrentPaper = () => {
    if (paperQuestionIds.length === 0 || !paperTitle.trim()) return;
    const newPaper: QuestionPaper = {
      id: `PAPER-${papers.length + 1}`,
      title: paperTitle.trim(),
      courseCode: paperCourse,
      examDate: paperDate,
      duration: paperDuration,
      instructions: paperInstructions.trim(),
      questionIds: paperQuestionIds,
      createdBy: user?.name || 'Faculty',
      createdAt: new Date().toISOString().slice(0, 10),
    };
    onSavePaper(newPaper);
    setStatusNotice(`Saved question paper "${newPaper.title}" (${paperTotalMarks} Marks).`);
  };

  const selectedCourseObj = courseMap.get(qCourse) || visibleCourses[0] || courses[0];

  return (
    <section id="qbms" aria-labelledby="qbms-heading" className="py-10 sm:py-14">
      <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        {/* Role-aware Workspace Header */}
        <div className="no-print flex flex-col gap-4 border-b border-slate-200 pb-6 lg:flex-row lg:items-end lg:justify-between">
          <div>
            <h1
              id="qbms-heading"
              className="font-display text-3xl font-bold tracking-tight text-slate-950"
            >
              Question Bank Management System
            </h1>
            <p className="mt-2 text-sm text-slate-700 hc-muted">
              {user
                ? `Signed in as ${user.name} (${user.role.toUpperCase()}) · ${user.subtitle.replace(/DAIBT1 Section 01|DAIBT1/gi, 'CAD 01')}`
                : 'Read-only preview. Sign in with Student (1–77), Faculty, Reviewer, or Admin credentials for full role permissions.'}
            </p>
          </div>

          <div className="flex flex-wrap items-center gap-3">
            {!user && (
              <button
                type="button"
                onClick={onGoToLogin}
                className="inline-flex min-h-11 items-center gap-2 rounded-lg bg-[#0B5394] px-4 py-2 text-sm font-semibold text-white hover:bg-[#083D6E] cursor-pointer"
              >
                <Lock className="h-4 w-4" aria-hidden="true" />
                <span>Sign In for Full Access</span>
              </button>
            )}
            {canReview && (
              <button
                type="button"
                onClick={() => setActiveTab('review')}
                className="inline-flex min-h-11 items-center gap-2 rounded-lg bg-[#9E3F27] px-4 py-2 text-sm font-semibold text-white hover:bg-[#82321E] cursor-pointer"
              >
                <ClipboardCheck className="h-4 w-4" aria-hidden="true" />
                <span>Open Review Queue ({reviewStats.pending + reviewStats.revision})</span>
              </button>
            )}
            {canManageQuestions && (
              <button
                type="button"
                onClick={openNewQuestionForm}
                className="inline-flex min-h-11 items-center gap-2 rounded-lg bg-[#0B5394] px-4 py-2 text-sm font-semibold text-white hover:bg-[#083D6E] cursor-pointer"
              >
                <Plus className="h-4 w-4" aria-hidden="true" />
                <span>Add Question</span>
              </button>
            )}
          </div>
        </div>

        {/* Live Feedback Banner */}
        {statusNotice && (
          <div
            role="status"
            aria-live="polite"
            className="no-print mt-4 flex items-center justify-between gap-4 rounded-lg border border-emerald-300 bg-emerald-50 px-4 py-3 text-sm text-emerald-950"
          >
            <div className="flex items-center gap-2">
              <CheckCircle2 className="h-4 w-4 text-emerald-700 shrink-0" aria-hidden="true" />
              <span>{statusNotice}</span>
            </div>
            <button
              type="button"
              onClick={() => setStatusNotice(null)}
              aria-label="Dismiss notification"
              className="min-h-8 min-w-8 inline-flex items-center justify-center rounded text-emerald-900 hover:bg-emerald-100 cursor-pointer"
            >
              <X className="h-4 w-4" aria-hidden="true" />
            </button>
          </div>
        )}

        {/* Role Dashboard Summary (FR-09) */}
        <div className="no-print mt-6 grid grid-cols-2 gap-4 rounded-xl border border-slate-200 bg-white p-5 sm:grid-cols-4 hc-surface">
          <div>
            <p className="text-xs font-medium text-slate-600 hc-muted">
              {!user || user.role === 'student' ? 'Approved Questions' : 'Total Questions'}
            </p>
            <p className="mt-1 font-mono text-2xl font-bold text-slate-950 tabular-nums">
              {visibleQuestions.length}
            </p>
          </div>
          <div>
            <p className="text-xs font-medium text-slate-600 hc-muted">
              {isFacultyScoped ? 'Assigned Subject' : 'Subjects Covered'}
            </p>
            <p className="mt-1 font-mono text-2xl font-bold text-slate-950 tabular-nums">
              {isFacultyScoped ? defaultScopedCourse : visibleCourses.length}
            </p>
          </div>
          {user?.role === 'student' ? (
            <div>
              <p className="text-xs font-medium text-slate-600 hc-muted">Questions Practiced</p>
              <p className="mt-1 font-mono text-2xl font-bold text-[#0B5394] tabular-nums">
                {practicedIds.length}
              </p>
            </div>
          ) : canReview ? (
            <div>
              <p className="text-xs font-medium text-slate-600 hc-muted">Pending Academic Review</p>
              <p className="mt-1 font-mono text-2xl font-bold text-[#9E3F27] tabular-nums">
                {reviewStats.pending} ({reviewStats.approved} Approved)
              </p>
            </div>
          ) : (
            <div>
              <p className="text-xs font-medium text-slate-600 hc-muted">Paper Builder Items</p>
              <p className="mt-1 font-mono text-2xl font-bold text-[#0B5394] tabular-nums">
                {paperQuestions.length} ({paperTotalMarks}M)
              </p>
            </div>
          )}
          <div>
            <p className="text-xs font-medium text-slate-600 hc-muted">Saved Papers</p>
            <p className="mt-1 font-mono text-2xl font-bold text-slate-950 tabular-nums">
              {visiblePapers.length}
            </p>
          </div>
        </div>

        {/* Workspace Mode Tabs */}
        <div
          role="tablist"
          aria-label="Question Bank Workspace sections"
          className="no-print mt-6 flex flex-wrap gap-2 border-b border-slate-200 pb-3"
        >
          <button
            type="button"
            role="tab"
            aria-selected={effectiveTab === 'bank'}
            onClick={() => setActiveTab('bank')}
            className={`inline-flex min-h-10 items-center gap-2 rounded-lg px-4 py-2 text-sm font-semibold transition-colors cursor-pointer ${
              effectiveTab === 'bank'
                ? 'bg-[#0D3B66] text-white'
                : 'bg-white border border-slate-300 text-slate-800 hover:bg-slate-100'
            }`}
          >
            <BookOpen className="h-4 w-4" aria-hidden="true" />
            <span>Question Repository</span>
          </button>

          {canReview && (
            <button
              type="button"
              role="tab"
              aria-selected={effectiveTab === 'review'}
              onClick={() => setActiveTab('review')}
              className={`inline-flex min-h-10 items-center gap-2 rounded-lg px-4 py-2 text-sm font-semibold transition-colors cursor-pointer ${
                effectiveTab === 'review'
                  ? 'bg-[#9E3F27] text-white'
                  : 'bg-white border border-slate-300 text-slate-800 hover:bg-[#FDF8F6]'
              }`}
            >
              <ClipboardCheck className="h-4 w-4" aria-hidden="true" />
              <span>Review Queue ({reviewStats.pending + reviewStats.revision})</span>
            </button>
          )}

          {canManageQuestions && (
            <button
              type="button"
              role="tab"
              aria-selected={effectiveTab === 'paper'}
              onClick={() => setActiveTab('paper')}
              className={`inline-flex min-h-10 items-center gap-2 rounded-lg px-4 py-2 text-sm font-semibold transition-colors cursor-pointer ${
                effectiveTab === 'paper'
                  ? 'bg-[#0D3B66] text-white'
                  : 'bg-white border border-slate-300 text-slate-800 hover:bg-slate-100'
              }`}
            >
              <FileText className="h-4 w-4" aria-hidden="true" />
              <span>Question Paper Builder ({paperQuestions.length})</span>
            </button>
          )}

          {canManageQuestions && (
            <button
              type="button"
              role="tab"
              aria-selected={effectiveTab === 'admin'}
              onClick={() => setActiveTab('admin')}
              className={`inline-flex min-h-10 items-center gap-2 rounded-lg px-4 py-2 text-sm font-semibold transition-colors cursor-pointer ${
                effectiveTab === 'admin'
                  ? 'bg-[#0D3B66] text-white'
                  : 'bg-white border border-slate-300 text-slate-800 hover:bg-slate-100'
              }`}
            >
              <Users className="h-4 w-4" aria-hidden="true" />
              <span>{canManageAdmin ? 'Users & Subjects' : 'Subjects & Units'}</span>
            </button>
          )}
        </div>

        {/* TAB 1: QUESTION REPOSITORY & STUDENT PRACTICE */}
        {effectiveTab === 'bank' && (
          <div className="no-print mt-6">
            {/* Subject Quick-Filter Cards */}
            <div
              role="group"
              aria-label="Quick filter by course"
              className="mb-4 flex flex-wrap gap-2"
            >
              {!isFacultyScoped && (
                <button
                  type="button"
                  aria-pressed={effectiveCourseFilter === 'ALL'}
                  onClick={() => onCourseFilterChange('ALL')}
                  className={`min-h-9 rounded-lg border px-3 py-1.5 text-xs font-semibold transition-colors cursor-pointer whitespace-nowrap ${
                    effectiveCourseFilter === 'ALL'
                      ? 'border-[#0B5394] bg-[#0B5394] text-white'
                      : 'border-slate-300 bg-white text-slate-800 hover:bg-slate-100'
                  }`}
                >
                  All Courses ({visibleQuestions.length})
                </button>
              )}
              {visibleCourses.map((c) => {
                const count = visibleQuestions.filter((q) => q.courseCode === c.code).length;
                const active = effectiveCourseFilter === c.code;
                return (
                  <button
                    key={c.code}
                    type="button"
                    aria-pressed={active}
                    onClick={() => onCourseFilterChange(c.code)}
                    className={`min-h-9 rounded-lg border px-3 py-1.5 font-mono text-xs font-semibold transition-colors cursor-pointer whitespace-nowrap tabular-nums ${
                      active
                        ? 'border-[#0B5394] bg-[#0B5394] text-white'
                        : 'border-slate-300 bg-white text-slate-800 hover:bg-slate-100'
                    }`}
                  >
                    {isFacultyScoped ? `${c.code} — ${c.name} (${count})` : `${c.code} (${count})`}
                  </button>
                );
              })}
            </div>

            {/* Search & Filters */}
            <div className="grid grid-cols-1 gap-3 rounded-xl border border-slate-200 bg-white p-4 sm:grid-cols-2 lg:grid-cols-4 hc-surface">
              <div className="relative">
                <label htmlFor="qb-search" className="block text-xs font-semibold text-slate-700">
                  Keyword Search
                </label>
                <div className="relative mt-1">
                  <Search
                    className="pointer-events-none absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-500"
                    aria-hidden="true"
                  />
                  <input
                    id="qb-search"
                    type="search"
                    value={search}
                    onChange={(e) => setSearch(e.target.value)}
                    placeholder="Topic, unit, or keyword..."
                    className="min-h-10 w-full rounded-lg border border-slate-300 bg-white pl-9 pr-3 py-2 text-sm text-slate-950"
                  />
                </div>
              </div>

              <div>
                <label htmlFor="qb-course-filter" className="block text-xs font-semibold text-slate-700">
                  Course
                </label>
                <select
                  id="qb-course-filter"
                  value={effectiveCourseFilter}
                  onChange={(e) => onCourseFilterChange(e.target.value)}
                  className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                >
                  {!isFacultyScoped && (
                    <option value="ALL">All {visibleCourses.length} Courses</option>
                  )}
                  {visibleCourses.map((c) => (
                    <option key={c.code} value={c.code}>
                      {c.code} — {c.name}
                    </option>
                  ))}
                </select>
              </div>

              <div>
                <label htmlFor="qb-diff-filter" className="block text-xs font-semibold text-slate-700">
                  Difficulty
                </label>
                <select
                  id="qb-diff-filter"
                  value={difficultyFilter}
                  onChange={(e) => setDifficultyFilter(e.target.value as DifficultyLevel | 'ALL')}
                  className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                >
                  <option value="ALL">All Difficulties</option>
                  <option value="Easy">Easy</option>
                  <option value="Medium">Medium</option>
                  <option value="Hard">Hard</option>
                </select>
              </div>

              <div>
                <label htmlFor="qb-type-filter" className="block text-xs font-semibold text-slate-700">
                  Question Type
                </label>
                <select
                  id="qb-type-filter"
                  value={typeFilter}
                  onChange={(e) => setTypeFilter(e.target.value as QuestionType | 'ALL')}
                  className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                >
                  <option value="ALL">All Types</option>
                  <option value="MCQ">MCQ</option>
                  <option value="Short Answer">Short Answer</option>
                  <option value="Long Answer">Long Answer</option>
                  <option value="Problem Solving">Problem Solving</option>
                </select>
              </div>
            </div>

            <p aria-live="polite" className="mt-4 text-xs font-medium text-slate-600 hc-muted">
              {!user || user.role === 'student'
                ? `Showing ${filteredQuestions.length} of ${visibleQuestions.length} reviewer-approved questions.`
                : `Showing ${filteredQuestions.length} of ${visibleQuestions.length} academic questions.`}
            </p>

            {/* Questions List */}
            {filteredQuestions.length === 0 ? (
              <div className="mt-4 rounded-xl border border-slate-200 bg-white p-8 text-center hc-surface">
                <p className="text-base font-semibold text-slate-900">
                  {!user || user.role === 'student'
                    ? 'No reviewer-approved questions match your selected filters yet.'
                    : 'No questions match your selected filters.'}
                </p>
                {(!user || user.role === 'student') && (
                  <p className="mt-1.5 text-xs text-slate-600 hc-muted">
                    Newly submitted questions become visible here once an Academic Reviewer approves
                    them.
                  </p>
                )}
                <button
                  type="button"
                  onClick={() => {
                    setSearch('');
                    onCourseFilterChange(isFacultyScoped ? defaultScopedCourse : 'ALL');
                    setDifficultyFilter('ALL');
                    setTypeFilter('ALL');
                  }}
                  className="mt-4 min-h-10 rounded-lg border border-slate-300 bg-white px-4 py-2 text-sm font-semibold text-slate-900 hover:bg-slate-100 cursor-pointer"
                >
                  Reset Filters
                </button>
              </div>
            ) : (
              <div className="mt-4 space-y-4">
                {filteredQuestions.map((q) => {
                  const course = courseMap.get(q.courseCode);
                  const isRevealed = Boolean(revealedIds[q.id]);
                  const isSelectedForPaper = paperQuestionIds.includes(q.id);
                  const isPracticed = practicedIds.includes(q.id);

                  return (
                    <article
                      key={q.id}
                      className="rounded-xl border border-slate-200 bg-white p-6 hc-surface"
                    >
                      <div className="flex flex-wrap items-start justify-between gap-4">
                        <p className="font-mono text-xs text-slate-600 hc-muted">
                          <span className="font-semibold text-[#0B5394]">{q.courseCode}</span>
                          <span aria-hidden="true"> · </span>
                          <span>{q.unit}</span>
                          <span aria-hidden="true"> · </span>
                          <span className="tabular-nums">{q.marks} Marks</span>
                          <span aria-hidden="true"> · </span>
                          <span>{q.difficulty}</span>
                          <span aria-hidden="true"> · </span>
                          <span>{q.questionType}</span>
                          <span aria-hidden="true"> · </span>
                          <span
                            className={`font-semibold ${
                              (q.reviewStatus ?? 'Pending Review') === 'Approved'
                                ? 'text-emerald-800'
                                : q.reviewStatus === 'Needs Revision'
                                  ? 'text-[#9E3F27]'
                                  : 'text-amber-800'
                            }`}
                          >
                            {q.reviewStatus ?? 'Pending Review'}
                          </span>
                        </p>

                        <span className="font-mono text-xs text-slate-500">
                          {q.id} · {q.createdBy}
                        </span>
                      </div>

                      <h2 className="mt-2 font-display text-base font-semibold text-slate-950">
                        {q.topic}
                      </h2>
                      <p className="mt-2 text-sm leading-relaxed text-slate-800">
                        {q.questionText}
                      </p>

                      {/* Interactive MCQ Options */}
                      {q.questionType === 'MCQ' && q.options && (
                        <fieldset className="mt-4 space-y-2">
                          <legend className="text-xs font-semibold text-slate-700">
                            Select an answer option to practice:
                          </legend>
                          {q.options.map((opt, idx) => {
                            const inputId = `${q.id}-opt-${idx}`;
                            const chosen = selectedMcqAnswers[q.id] === opt;
                            return (
                              <label
                                key={inputId}
                                htmlFor={inputId}
                                className={`flex min-h-10 cursor-pointer items-center gap-3 rounded-lg border px-3 py-2 text-sm transition-colors ${
                                  chosen
                                    ? 'border-[#0B5394] bg-[#F0F6FC] text-slate-950 font-medium'
                                    : 'border-slate-200 bg-white text-slate-800 hover:bg-slate-50'
                                }`}
                              >
                                <input
                                  id={inputId}
                                  type="radio"
                                  name={`mcq-${q.id}`}
                                  value={opt}
                                  checked={chosen}
                                  onChange={() => {
                                    setSelectedMcqAnswers((prev) => ({ ...prev, [q.id]: opt }));
                                    onMarkPracticed(q.id);
                                  }}
                                  className="h-4 w-4 text-[#0B5394]"
                                />
                                <span>{opt}</span>
                              </label>
                            );
                          })}
                        </fieldset>
                      )}

                      {/* Reviewer Note (visible when provided) */}
                      {q.reviewNote && (
                        <div className="mt-4 rounded-lg border border-[#EAC8BE] bg-[#FDF8F6] px-4 py-3 text-xs text-slate-900">
                          <p className="font-semibold text-[#9E3F27]">
                            Reviewer Feedback{q.reviewedBy ? ` (${q.reviewedBy})` : ''}:
                          </p>
                          <p className="mt-1 text-slate-800">{q.reviewNote}</p>
                        </div>
                      )}

                      {/* Solution Disclosure */}
                      {isRevealed && (
                        <div className="mt-4 rounded-lg border border-slate-200 bg-slate-50 p-4 text-sm text-slate-900">
                          <p className="text-xs font-bold text-slate-800">
                            Model Answer / Solution ({course?.facultyName ?? q.createdBy})
                          </p>
                          <p className="mt-1 leading-relaxed">{q.answer}</p>
                        </div>
                      )}

                      {/* Action Bar */}
                      <div className="mt-5 flex flex-wrap items-center justify-between gap-3 border-t border-slate-200 pt-4">
                        <div className="flex flex-wrap items-center gap-2">
                          <button
                            type="button"
                            aria-expanded={isRevealed}
                            onClick={() => {
                              setRevealedIds((prev) => ({ ...prev, [q.id]: !prev[q.id] }));
                              if (!isRevealed) {
                                onMarkPracticed(q.id);
                              }
                            }}
                            className="inline-flex min-h-10 items-center gap-1.5 rounded-lg border border-slate-300 bg-white px-3.5 py-1.5 text-xs font-semibold text-slate-900 hover:bg-slate-100 cursor-pointer"
                          >
                            <span>{isRevealed ? 'Hide Solution' : 'Check Answer / Solution'}</span>
                          </button>

                          {user?.role === 'student' && isPracticed && (
                            <span className="inline-flex items-center gap-1 text-xs font-semibold text-emerald-800">
                              <CheckCircle2 className="h-3.5 w-3.5" aria-hidden="true" />
                              <span>Practiced</span>
                            </span>
                          )}
                        </div>

                        {canManageQuestions && (
                          <div className="flex flex-wrap items-center gap-2">
                            <button
                              type="button"
                              aria-pressed={isSelectedForPaper}
                              onClick={() => togglePaperSelection(q.id)}
                              className={`inline-flex min-h-10 items-center gap-1.5 rounded-lg px-3.5 py-1.5 text-xs font-semibold transition-colors cursor-pointer ${
                                isSelectedForPaper
                                  ? 'bg-[#0B5394] text-white hover:bg-[#083D6E]'
                                  : 'border border-slate-300 bg-white text-slate-900 hover:bg-slate-100'
                              }`}
                            >
                              <FileText className="h-3.5 w-3.5" aria-hidden="true" />
                              <span>
                                {isSelectedForPaper ? 'In Question Paper' : 'Add to Paper'}
                              </span>
                            </button>

                            <button
                              type="button"
                              onClick={() => openEditQuestionForm(q)}
                              aria-label={`Edit question ${q.id}`}
                              className="inline-flex min-h-10 items-center gap-1.5 rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-xs font-semibold text-slate-900 hover:bg-slate-100 cursor-pointer"
                            >
                              <Edit3 className="h-3.5 w-3.5" aria-hidden="true" />
                              <span>Edit</span>
                            </button>

                            <button
                              type="button"
                              onClick={() => {
                                onDeleteQuestion(q.id);
                                setPaperQuestionIds((prev) => prev.filter((item) => item !== q.id));
                                setStatusNotice(`Deleted question ${q.id}.`);
                              }}
                              aria-label={`Delete question ${q.id}`}
                              className="inline-flex min-h-10 items-center gap-1.5 rounded-lg border border-red-200 bg-white px-3 py-1.5 text-xs font-semibold text-red-800 hover:bg-red-50 cursor-pointer"
                            >
                              <Trash2 className="h-3.5 w-3.5" aria-hidden="true" />
                              <span>Delete</span>
                            </button>
                          </div>
                        )}
                      </div>
                    </article>
                  );
                })}
              </div>
            )}
          </div>
        )}

        {/* TAB 2 (REVIEWER ONLY): ACADEMIC REVIEW QUEUE */}
        {effectiveTab === 'review' && canReview && (
          <div className="no-print mt-6 space-y-6">
            <div className="flex flex-col gap-4 rounded-xl border border-[#EAC8BE] bg-[#FDF8F6] p-6 sm:flex-row sm:items-center sm:justify-between">
              <div>
                <h2 className="font-display text-xl font-bold text-slate-950">
                  Academic Reviewer Vetting Queue
                </h2>
                <p className="mt-1 text-sm text-slate-700">
                  Separate Reviewer Workspace ({user?.name}). Inspect question accuracy, verify
                  model solutions, and either Approve for exams or return with Revision notes.
                </p>
              </div>
              <div className="flex flex-wrap gap-4 font-mono text-xs font-semibold">
                <span className="text-amber-900">{reviewStats.pending} Pending</span>
                <span className="text-[#9E3F27]">{reviewStats.revision} Revision</span>
                <span className="text-emerald-800">{reviewStats.approved} Approved</span>
              </div>
            </div>

            {/* Review Status Filter */}
            <div className="flex flex-wrap gap-2" role="group" aria-label="Filter review queue by status">
              {(['ALL', 'Pending Review', 'Needs Revision', 'Approved'] as const).map((status) => (
                <button
                  key={status}
                  type="button"
                  aria-pressed={reviewFilter === status}
                  onClick={() => setReviewFilter(status)}
                  className={`min-h-9 rounded-lg border px-3.5 py-1.5 text-xs font-semibold transition-colors cursor-pointer ${
                    reviewFilter === status
                      ? 'border-[#9E3F27] bg-[#9E3F27] text-white'
                      : 'border-slate-300 bg-white text-slate-800 hover:bg-slate-100'
                  }`}
                >
                  {status === 'ALL' ? `All Questions (${questions.length})` : status}
                </button>
              ))}
            </div>

            <div className="space-y-4">
              {questions
                .filter((q) => {
                  if (reviewFilter === 'ALL') return true;
                  return (q.reviewStatus ?? 'Pending Review') === reviewFilter;
                })
                .map((q) => {
                  const status = q.reviewStatus ?? 'Pending Review';
                  const draftNote = reviewDraftNotes[q.id] ?? q.reviewNote ?? '';
                  return (
                    <article
                      key={`rev-${q.id}`}
                      className="rounded-xl border border-slate-200 bg-white p-6 hc-surface"
                    >
                      <div className="flex flex-wrap items-start justify-between gap-4">
                        <p className="font-mono text-xs text-slate-600 hc-muted">
                          <span className="font-semibold text-[#0B5394]">{q.courseCode}</span>
                          <span aria-hidden="true"> · </span>
                          <span>{q.unit}</span>
                          <span aria-hidden="true"> · </span>
                          <span>{q.marks} Marks</span>
                          <span aria-hidden="true"> · </span>
                          <span>Author: {q.createdBy}</span>
                        </p>
                        <span
                          className={`inline-flex items-center gap-1.5 font-mono text-xs font-bold ${
                            status === 'Approved'
                              ? 'text-emerald-800'
                              : status === 'Needs Revision'
                                ? 'text-[#9E3F27]'
                                : 'text-amber-800'
                          }`}
                        >
                          {status === 'Approved' ? (
                            <CheckCircle2 className="h-3.5 w-3.5" aria-hidden="true" />
                          ) : (
                            <AlertCircle className="h-3.5 w-3.5" aria-hidden="true" />
                          )}
                          <span>{status}</span>
                        </span>
                      </div>

                      <h3 className="mt-2 font-display text-base font-bold text-slate-950">
                        {q.topic} ({q.id})
                      </h3>
                      <p className="mt-2 text-sm text-slate-800">{q.questionText}</p>

                      <div className="mt-3 rounded-lg border border-slate-200 bg-slate-50 p-3 text-xs text-slate-800">
                        <span className="font-semibold text-slate-950">Model Answer: </span>
                        {q.answer}
                      </div>

                      <div className="mt-4 border-t border-slate-200 pt-4">
                        <label
                          htmlFor={`review-note-${q.id}`}
                          className="block text-xs font-semibold text-slate-800"
                        >
                          Reviewer Note / Feedback
                        </label>
                        <div className="mt-1.5 flex flex-col gap-3 sm:flex-row sm:items-center">
                          <input
                            id={`review-note-${q.id}`}
                            type="text"
                            value={draftNote}
                            onChange={(e) =>
                              setReviewDraftNotes((prev) => ({
                                ...prev,
                                [q.id]: e.target.value,
                              }))
                            }
                            placeholder="Optional verification comment or revision instructions..."
                            className="min-h-10 flex-1 rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                          />
                          <div className="flex flex-wrap gap-2 shrink-0">
                            <button
                              type="button"
                              onClick={() => {
                                onReviewQuestion(q.id, 'Approved', draftNote);
                                setStatusNotice(
                                  `Approved question ${q.id} — now visible to students.`
                                );
                              }}
                              className="inline-flex min-h-10 items-center gap-1.5 rounded-lg bg-[#0B5394] px-4 py-2 text-xs font-semibold text-white hover:bg-[#083D6E] cursor-pointer"
                            >
                              <CheckCircle2 className="h-4 w-4" aria-hidden="true" />
                              <span>Approve</span>
                            </button>
                            <button
                              type="button"
                              onClick={() => {
                                onReviewQuestion(q.id, 'Needs Revision', draftNote);
                                setStatusNotice(
                                  `Marked question ${q.id} as Needs Revision — hidden from students until approved.`
                                );
                              }}
                              className="inline-flex min-h-10 items-center gap-1.5 rounded-lg bg-[#9E3F27] px-4 py-2 text-xs font-semibold text-white hover:bg-[#82321E] cursor-pointer"
                            >
                              <AlertCircle className="h-4 w-4" aria-hidden="true" />
                              <span>Needs Revision</span>
                            </button>
                          </div>
                        </div>
                      </div>
                    </article>
                  );
                })}
            </div>
          </div>
        )}

        {/* TAB 3: QUESTION PAPER BUILDER & PRINT PREVIEW (FR-07) */}
        {effectiveTab === 'paper' && canManageQuestions && (
          <div className="mt-6 grid grid-cols-1 gap-8 lg:grid-cols-12">
            <div className="no-print lg:col-span-5 rounded-xl border border-slate-200 bg-white p-6 hc-surface">
              <h2 className="font-display text-lg font-bold text-slate-950">
                Paper Metadata &amp; Instructions
              </h2>
              <div className="mt-4 space-y-4">
                <div>
                  <label htmlFor="paper-title" className="block text-xs font-semibold text-slate-800">
                    Examination Title
                  </label>
                  <input
                    id="paper-title"
                    type="text"
                    value={paperTitle}
                    onChange={(e) => setPaperTitle(e.target.value)}
                    className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                  />
                </div>

                <div>
                  <label htmlFor="paper-course" className="block text-xs font-semibold text-slate-800">
                    Course
                  </label>
                  <select
                    id="paper-course"
                    value={paperCourse}
                    onChange={(e) => setPaperCourse(e.target.value)}
                    className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                  >
                    {visibleCourses.map((c) => (
                      <option key={c.code} value={c.code}>
                        {c.code} — {c.name}
                      </option>
                    ))}
                  </select>
                </div>

                <div className="grid grid-cols-2 gap-3">
                  <div>
                    <label htmlFor="paper-date" className="block text-xs font-semibold text-slate-800">
                      Exam Date
                    </label>
                    <input
                      id="paper-date"
                      type="date"
                      value={paperDate}
                      onChange={(e) => setPaperDate(e.target.value)}
                      className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                    />
                  </div>
                  <div>
                    <label htmlFor="paper-duration" className="block text-xs font-semibold text-slate-800">
                      Duration
                    </label>
                    <input
                      id="paper-duration"
                      type="text"
                      value={paperDuration}
                      onChange={(e) => setPaperDuration(e.target.value)}
                      className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                    />
                  </div>
                </div>

                <div>
                  <label htmlFor="paper-instructions" className="block text-xs font-semibold text-slate-800">
                    General Instructions
                  </label>
                  <textarea
                    id="paper-instructions"
                    rows={3}
                    value={paperInstructions}
                    onChange={(e) => setPaperInstructions(e.target.value)}
                    className="mt-1 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                  />
                </div>

                <div className="flex flex-wrap gap-2 pt-2">
                  <button
                    type="button"
                    onClick={handleSaveCurrentPaper}
                    disabled={paperQuestions.length === 0}
                    className="min-h-10 flex-1 rounded-lg bg-[#0B5394] px-4 py-2 text-sm font-semibold text-white hover:bg-[#083D6E] disabled:opacity-50 cursor-pointer"
                  >
                    Save Paper ({paperTotalMarks} Marks)
                  </button>
                  <button
                    type="button"
                    onClick={() => setPreviewPaperOpen((prev) => !prev)}
                    className="min-h-10 rounded-lg border border-slate-300 bg-white px-4 py-2 text-sm font-semibold text-slate-900 hover:bg-slate-100 cursor-pointer"
                  >
                    {previewPaperOpen ? 'Hide Preview' : 'Print Preview'}
                  </button>
                </div>
              </div>
            </div>

            <div className="lg:col-span-7 space-y-6">
              <div className="no-print rounded-xl border border-slate-200 bg-white p-6 hc-surface">
                <div className="flex items-center justify-between gap-4">
                  <h2 className="font-display text-lg font-bold text-slate-950">
                    Selected Questions ({paperQuestions.length})
                  </h2>
                  <p className="font-mono text-sm font-bold text-[#0B5394] tabular-nums">
                    Total: {paperTotalMarks} Marks
                  </p>
                </div>

                {paperQuestions.length === 0 ? (
                  <p className="mt-4 text-sm text-slate-600">
                    No questions selected yet. Return to the Question Repository tab and click
                    &ldquo;Add to Paper&rdquo; on any question.
                  </p>
                ) : (
                  <ol className="mt-4 divide-y divide-slate-200">
                    {paperQuestions.map((pq, idx) => (
                      <li
                        key={pq.id}
                        className="flex items-start justify-between gap-4 py-3.5 text-sm"
                      >
                        <div>
                          <p className="font-mono text-xs text-slate-600">
                            Q{idx + 1} · {pq.courseCode} · {pq.marks} Marks
                          </p>
                          <p className="mt-1 text-slate-900">{pq.questionText}</p>
                        </div>
                        <div className="flex items-center gap-1 shrink-0">
                          <button
                            type="button"
                            onClick={() => movePaperQuestion(idx, -1)}
                            disabled={idx === 0}
                            aria-label={`Move question ${idx + 1} up`}
                            className="min-h-9 min-w-9 inline-flex items-center justify-center rounded border border-slate-300 bg-white text-slate-800 hover:bg-slate-100 disabled:opacity-40 cursor-pointer"
                          >
                            <ArrowUp className="h-4 w-4" aria-hidden="true" />
                          </button>
                          <button
                            type="button"
                            onClick={() => movePaperQuestion(idx, 1)}
                            disabled={idx === paperQuestions.length - 1}
                            aria-label={`Move question ${idx + 1} down`}
                            className="min-h-9 min-w-9 inline-flex items-center justify-center rounded border border-slate-300 bg-white text-slate-800 hover:bg-slate-100 disabled:opacity-40 cursor-pointer"
                          >
                            <ArrowDown className="h-4 w-4" aria-hidden="true" />
                          </button>
                          <button
                            type="button"
                            onClick={() => togglePaperSelection(pq.id)}
                            aria-label={`Remove question ${idx + 1} from paper`}
                            className="min-h-9 min-w-9 inline-flex items-center justify-center rounded border border-red-200 bg-white text-red-700 hover:bg-red-50 cursor-pointer"
                          >
                            <Trash2 className="h-4 w-4" aria-hidden="true" />
                          </button>
                        </div>
                      </li>
                    ))}
                  </ol>
                )}
              </div>

              {/* Printable Question Paper Preview */}
              {previewPaperOpen && (
                <article
                  aria-label="Printable Question Paper Preview"
                  className="print-paper rounded-xl border border-slate-300 bg-white p-8"
                >
                  <div className="flex items-start justify-between gap-4 border-b border-slate-300 pb-4">
                    <div className="flex items-start gap-3">
                      <img
                        src="/assets/aistudio/vvitu_logo_1b138b4e.jpeg"
                        alt="VVIT University logo"
                        referrerPolicy="no-referrer"
                        className="h-12 w-auto rounded border border-slate-200 bg-white p-0.5 object-contain shrink-0"
                      />
                      <div>
                        <p className="text-xs font-bold uppercase tracking-wider text-slate-700">
                          {INSTITUTION_META.university}
                        </p>
                        <h3 className="mt-1 font-display text-xl font-bold text-slate-950">
                          {paperTitle}
                        </h3>
                        <p className="mt-1 text-sm text-slate-800">
                          {paperCourse} — {courseMap.get(paperCourse)?.name}
                        </p>
                      </div>
                    </div>
                    <button
                      type="button"
                      onClick={() => window.print()}
                      className="no-print inline-flex min-h-10 items-center gap-2 rounded-lg bg-[#0D3B66] px-4 py-2 text-xs font-semibold text-white hover:bg-[#083D6E] whitespace-nowrap shrink-0 cursor-pointer"
                    >
                      <Printer className="h-4 w-4" aria-hidden="true" />
                      <span>Print / Save PDF</span>
                    </button>
                  </div>

                  <div className="mt-3 flex flex-wrap justify-between gap-2 text-xs font-semibold text-slate-700">
                    <span>Date: {paperDate}</span>
                    <span>Duration: {paperDuration}</span>
                    <span>Max. Marks: {paperTotalMarks}</span>
                  </div>

                  <p className="mt-3 border-b border-slate-200 pb-3 text-xs italic text-slate-700">
                    Instructions: {paperInstructions}
                  </p>

                  <ol className="mt-4 space-y-4 text-sm text-slate-900">
                    {paperQuestions.map((pq, idx) => (
                      <li key={`print-${pq.id}`} className="flex justify-between gap-4">
                        <div>
                          <span className="font-bold">{idx + 1}. </span>
                          <span>{pq.questionText}</span>
                          {pq.options && (
                            <ul className="mt-1.5 ml-5 list-disc space-y-0.5 text-xs text-slate-800">
                              {pq.options.map((o, oi) => (
                                <li key={oi}>{o}</li>
                              ))}
                            </ul>
                          )}
                        </div>
                        <span className="font-mono text-xs font-bold shrink-0 tabular-nums">
                          [{pq.marks}M]
                        </span>
                      </li>
                    ))}
                  </ol>
                </article>
              )}
            </div>
          </div>
        )}

        {/* TAB 4: SUBJECTS & USER GOVERNANCE (FR-02, FR-03) */}
        {effectiveTab === 'admin' && canManageQuestions && (
          <div className="no-print mt-6 grid grid-cols-1 gap-8 lg:grid-cols-12">
            {/* Subject & Unit Management */}
            <div className="lg:col-span-5 rounded-xl border border-slate-200 bg-white p-6 hc-surface">
              <h2 className="font-display text-lg font-bold text-slate-950">
                Subject &amp; Unit Management
              </h2>
              <p className="mt-1 text-xs text-slate-600 hc-muted">
                {isFacultyScoped
                  ? `Manage syllabus units for your assigned course (${defaultScopedCourse}).`
                  : `Add new syllabus units to any of the ${visibleCourses.length} CAD 01 courses.`}
              </p>

              <form
                className="mt-4 space-y-3"
                onSubmit={(e) => {
                  e.preventDefault();
                  if (newUnitName.trim().length < 3) return;
                  onAddUnitToCourse(newUnitCourse, newUnitName.trim());
                  setStatusNotice(`Added unit "${newUnitName.trim()}" to ${newUnitCourse}.`);
                  setNewUnitName('');
                }}
              >
                <div>
                  <label htmlFor="unit-course" className="block text-xs font-semibold text-slate-800">
                    Select Course
                  </label>
                  <select
                    id="unit-course"
                    value={newUnitCourse}
                    onChange={(e) => setNewUnitCourse(e.target.value)}
                    className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                  >
                    {visibleCourses.map((c) => (
                      <option key={c.code} value={c.code}>
                        {c.code} — {c.name}
                      </option>
                    ))}
                  </select>
                </div>

                <div>
                  <label htmlFor="unit-name" className="block text-xs font-semibold text-slate-800">
                    New Unit Title
                  </label>
                  <input
                    id="unit-name"
                    type="text"
                    required
                    value={newUnitName}
                    onChange={(e) => setNewUnitName(e.target.value)}
                    placeholder="e.g., Unit V: Dynamic Programming"
                    className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                  />
                </div>

                <button
                  type="submit"
                  className="min-h-10 w-full rounded-lg bg-[#0B5394] px-4 py-2 text-sm font-semibold text-white hover:bg-[#083D6E] cursor-pointer"
                >
                  Add Syllabus Unit
                </button>
              </form>

              <div className="mt-6 border-t border-slate-200 pt-4">
                <h3 className="text-xs font-bold text-slate-800">
                  Units for {newUnitCourse}
                </h3>
                <ul className="mt-2 space-y-1.5 text-xs text-slate-700">
                  {(courseMap.get(newUnitCourse)?.units ?? []).map((u, idx) => (
                    <li key={idx} className="rounded bg-slate-50 px-2.5 py-1.5">
                      {u}
                    </li>
                  ))}
                </ul>
              </div>
            </div>

            {/* Admin User Account Management (FR-02) */}
            <div className="lg:col-span-7 rounded-xl border border-slate-200 bg-white p-6 hc-surface">
              <h2 className="font-display text-lg font-bold text-slate-950">
                Student Account Status Governance (1–77)
              </h2>
              <p className="mt-1 text-xs text-slate-600 hc-muted">
                {canManageAdmin
                  ? 'Administrators can activate or mark student roll numbers as Dropped.'
                  : 'Read-only roster overview. Sign in as Administrator to modify account status.'}
              </p>

              <div className="mt-4">
                <label htmlFor="admin-student-search" className="sr-only">
                  Filter student accounts
                </label>
                <input
                  id="admin-student-search"
                  type="search"
                  value={adminStudentSearch}
                  onChange={(e) => setAdminStudentSearch(e.target.value)}
                  placeholder="Search by roll number or student name..."
                  className="min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                />
              </div>

              <div className="mt-4 max-h-96 overflow-y-auto divide-y divide-slate-200 border border-slate-200 rounded-lg">
                {students
                  .filter((s) => {
                    const q = adminStudentSearch.trim().toLowerCase();
                    if (!q) return true;
                    return (
                      s.rollNo.toLowerCase().includes(q) || s.name.toLowerCase().includes(q)
                    );
                  })
                  .map((s) => (
                    <div
                      key={s.rollNo}
                      className="flex items-center justify-between gap-3 px-4 py-2.5 text-xs"
                    >
                      <div className="min-w-0">
                        <p className="font-mono font-semibold text-slate-950">{s.rollNo}</p>
                        <p className="text-slate-700 truncate">{s.name}</p>
                      </div>
                      <div className="flex items-center gap-3 shrink-0">
                        <span
                          className={`font-semibold ${
                            s.status === 'Active' ? 'text-emerald-800' : 'text-red-800'
                          }`}
                        >
                          {s.status}
                        </span>
                        {canManageAdmin && (
                          <button
                            type="button"
                            onClick={() => onToggleStudentStatus(s.rollNo)}
                            className="min-h-8 rounded border border-slate-300 bg-white px-2.5 py-1 font-semibold text-slate-900 hover:bg-slate-100 cursor-pointer"
                          >
                            {s.status === 'Active' ? 'Mark Dropped' : 'Activate'}
                          </button>
                        )}
                      </div>
                    </div>
                  ))}
              </div>
            </div>
          </div>
        )}

        {/* Add / Edit Question Dialog */}
        {formOpen && (
          <div
            role="dialog"
            aria-modal="true"
            aria-labelledby="question-modal-title"
            className="no-print fixed inset-0 z-50 flex items-center justify-center bg-slate-950/50 p-4 overflow-y-auto"
          >
            <div className="w-full max-w-2xl rounded-xl border border-slate-200 bg-white p-6 shadow-2xl hc-surface my-8">
              <div className="flex items-center justify-between border-b border-slate-200 pb-4">
                <h2 id="question-modal-title" className="font-display text-xl font-bold text-slate-950">
                  {editingQuestion ? `Edit Question ${editingQuestion.id}` : 'Add New Question'}
                </h2>
                <button
                  type="button"
                  onClick={() => setFormOpen(false)}
                  aria-label="Close question form"
                  className="min-h-10 min-w-10 inline-flex items-center justify-center rounded-lg border border-slate-300 text-slate-900 hover:bg-slate-100 cursor-pointer"
                >
                  <X className="h-5 w-5" aria-hidden="true" />
                </button>
              </div>

              <form onSubmit={handleSaveQuestion} noValidate className="mt-5 space-y-4">
                <div className="grid grid-cols-1 gap-4 sm:grid-cols-2">
                  <div>
                    <label htmlFor="q-course" className="block text-xs font-semibold text-slate-800">
                      Course (Required)
                    </label>
                    <select
                      id="q-course"
                      value={qCourse}
                      onChange={(e) => {
                        const code = e.target.value;
                        setQCourse(code);
                        const found = courseMap.get(code);
                        if (found && found.units.length > 0) {
                          setQUnit(found.units[0]);
                        }
                      }}
                      className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                    >
                      {visibleCourses.map((c) => (
                        <option key={c.code} value={c.code}>
                          {c.code} — {c.name}
                        </option>
                      ))}
                    </select>
                  </div>

                  <div>
                    <label htmlFor="q-unit" className="block text-xs font-semibold text-slate-800">
                      Unit (Required)
                    </label>
                    <select
                      id="q-unit"
                      value={qUnit}
                      onChange={(e) => setQUnit(e.target.value)}
                      aria-invalid={Boolean(formErrors.unit)}
                      className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                    >
                      {(selectedCourseObj?.units ?? []).map((u) => (
                        <option key={u} value={u}>
                          {u}
                        </option>
                      ))}
                    </select>
                    {formErrors.unit && (
                      <p className="mt-1 text-xs text-red-700">{formErrors.unit}</p>
                    )}
                  </div>
                </div>

                <div className="grid grid-cols-1 gap-4 sm:grid-cols-3">
                  <div>
                    <label htmlFor="q-type" className="block text-xs font-semibold text-slate-800">
                      Question Type
                    </label>
                    <select
                      id="q-type"
                      value={qType}
                      onChange={(e) => setQType(e.target.value as QuestionType)}
                      className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                    >
                      <option value="MCQ">MCQ</option>
                      <option value="Short Answer">Short Answer</option>
                      <option value="Long Answer">Long Answer</option>
                      <option value="Problem Solving">Problem Solving</option>
                    </select>
                  </div>

                  <div>
                    <label htmlFor="q-diff" className="block text-xs font-semibold text-slate-800">
                      Difficulty
                    </label>
                    <select
                      id="q-diff"
                      value={qDiff}
                      onChange={(e) => setQDiff(e.target.value as DifficultyLevel)}
                      className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                    >
                      <option value="Easy">Easy</option>
                      <option value="Medium">Medium</option>
                      <option value="Hard">Hard</option>
                    </select>
                  </div>

                  <div>
                    <label htmlFor="q-marks" className="block text-xs font-semibold text-slate-800">
                      Marks (1–25)
                    </label>
                    <input
                      id="q-marks"
                      type="number"
                      min={1}
                      max={25}
                      value={qMarks}
                      onChange={(e) => setQMarks(Number(e.target.value))}
                      aria-invalid={Boolean(formErrors.marks)}
                      className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 font-mono text-sm text-slate-950"
                    />
                    {formErrors.marks && (
                      <p className="mt-1 text-xs text-red-700">{formErrors.marks}</p>
                    )}
                  </div>
                </div>

                <div>
                  <label htmlFor="q-topic" className="block text-xs font-semibold text-slate-800">
                    Topic Title (Required)
                  </label>
                  <input
                    id="q-topic"
                    type="text"
                    value={qTopic}
                    onChange={(e) => setQTopic(e.target.value)}
                    aria-invalid={Boolean(formErrors.topic)}
                    placeholder="e.g., Polymorphism & Abstract Classes"
                    className="mt-1 min-h-10 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                  />
                  {formErrors.topic && (
                    <p className="mt-1 text-xs text-red-700">{formErrors.topic}</p>
                  )}
                </div>

                <div>
                  <label htmlFor="q-text" className="block text-xs font-semibold text-slate-800">
                    Question Statement (Required)
                  </label>
                  <textarea
                    id="q-text"
                    rows={3}
                    value={qText}
                    onChange={(e) => setQText(e.target.value)}
                    aria-invalid={Boolean(formErrors.questionText)}
                    placeholder="Enter the full academic question..."
                    className="mt-1 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                  />
                  {formErrors.questionText && (
                    <p className="mt-1 text-xs text-red-700">{formErrors.questionText}</p>
                  )}
                </div>

                {qType === 'MCQ' && (
                  <div>
                    <label htmlFor="q-options" className="block text-xs font-semibold text-slate-800">
                      MCQ Choices (One option per line)
                    </label>
                    <textarea
                      id="q-options"
                      rows={4}
                      value={qOptionsText}
                      onChange={(e) => setQOptionsText(e.target.value)}
                      aria-invalid={Boolean(formErrors.optionsText)}
                      placeholder={'Option A\nOption B\nOption C\nOption D'}
                      className="mt-1 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                    />
                    {formErrors.optionsText && (
                      <p className="mt-1 text-xs text-red-700">{formErrors.optionsText}</p>
                    )}
                  </div>
                )}

                <div>
                  <label htmlFor="q-answer" className="block text-xs font-semibold text-slate-800">
                    Answer / Solution Key (Required)
                  </label>
                  <textarea
                    id="q-answer"
                    rows={3}
                    value={qAnswer}
                    onChange={(e) => setQAnswer(e.target.value)}
                    aria-invalid={Boolean(formErrors.answer)}
                    placeholder="Provide the expected answer or evaluation rubric..."
                    className="mt-1 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-950"
                  />
                  {formErrors.answer && (
                    <p className="mt-1 text-xs text-red-700">{formErrors.answer}</p>
                  )}
                </div>

                <div className="flex justify-end gap-3 border-t border-slate-200 pt-4">
                  <button
                    type="button"
                    onClick={() => setFormOpen(false)}
                    className="min-h-10 rounded-lg border border-slate-300 bg-white px-4 py-2 text-sm font-semibold text-slate-900 hover:bg-slate-100 cursor-pointer"
                  >
                    Cancel
                  </button>
                  <button
                    type="submit"
                    className="min-h-10 rounded-lg bg-[#0B5394] px-5 py-2 text-sm font-semibold text-white hover:bg-[#083D6E] cursor-pointer"
                  >
                    {editingQuestion ? 'Save Changes' : 'Save Question'}
                  </button>
                </div>
              </form>
            </div>
          </div>
        )}
      </div>
    </section>
  );
};
```

---

# 2. Additional Source Code Snippets

# Source Code Snippets
## Project: VVITU Question Bank & Academic Portal for CAD 01

**Source file:** `src/App.tsx`  
**Technology:** React, TypeScript  
**Note:** These snippets are extracted from the App.tsx code supplied by the project team. They are selected examples, not the complete application source code.

---

## 1. React State Management

This section manages the active page, selected login role, authenticated user, questions, question papers, courses, students, and accessibility preferences.

```tsx
const [activeSection, setActiveSection] = useState<NavSection>('overview');
const [selectedLoginRole, setSelectedLoginRole] = useState<UserRole>('student');

const [user, setUser] = useState<AuthenticatedUser | null>(() =>
  readStored<AuthenticatedUser | null>(STORAGE_KEYS.user, null)
);

const [questions, setQuestions] = useState<QuestionItem[]>(() =>
  readStored<QuestionItem[]>(STORAGE_KEYS.questions, INITIAL_QUESTIONS)
);

const [papers, setPapers] = useState<QuestionPaper[]>(() =>
  readStored<QuestionPaper[]>(STORAGE_KEYS.papers, [])
);

const [courses, setCourses] = useState<CourseInfo[]>(() =>
  readStored<CourseInfo[]>(STORAGE_KEYS.courses, COURSES_AND_FACULTY)
);

const [students, setStudents] = useState<StudentRecord[]>(() =>
  readStored<StudentRecord[]>(STORAGE_KEYS.students, STUDENT_ROSTER)
);
```

## 2. Local Storage Data Retrieval

The `readStored` function retrieves previously saved data from browser local storage. If the data is unavailable or cannot be parsed, it returns the supplied fallback value.

```tsx
function readStored<T>(key: string, fallback: T): T {
  try {
    const raw = window.localStorage.getItem(key);
    if (!raw) return fallback;
    return JSON.parse(raw) as T;
  } catch {
    return fallback;
  }
}
```

## 3. Saving Application Data

These React effects save user, question, paper, course, and student data whenever the corresponding state changes.

```tsx
useEffect(() => {
  window.localStorage.setItem(STORAGE_KEYS.user, JSON.stringify(user));
}, [user]);

useEffect(() => {
  window.localStorage.setItem(STORAGE_KEYS.questions, JSON.stringify(questions));
}, [questions]);

useEffect(() => {
  window.localStorage.setItem(STORAGE_KEYS.papers, JSON.stringify(papers));
}, [papers]);

useEffect(() => {
  window.localStorage.setItem(STORAGE_KEYS.courses, JSON.stringify(courses));
}, [courses]);

useEffect(() => {
  window.localStorage.setItem(STORAGE_KEYS.students, JSON.stringify(students));
}, [students]);
```

## 4. Navigation Between Application Sections

The `navigateTo` function changes the active section and scrolls the page to the top.

```tsx
const navigateTo = (section: NavSection) => {
  setActiveSection(section);
  window.scrollTo({ top: 0, behavior: 'auto' });
};
```

## 5. Handling Successful Login

When the login component reports a successful login, the application stores the authenticated user, clears the login prefill, sets the course filter according to the user's role, and opens the Question Bank workspace.

```tsx
onLoginSuccess={(authedUser) => {
  setUser(authedUser);
  setLoginPrefill(null);

  if (authedUser.role === 'faculty' && authedUser.courseCode) {
    setQbCourseFilter(authedUser.courseCode);
  } else {
    setQbCourseFilter('ALL');
  }

  navigateTo('qbms');
}}
```

## 6. Adding, Updating, and Deleting Questions

These callbacks update the question state when a question is added, edited, or deleted.

```tsx
onAddQuestion={(newQ) =>
  setQuestions((prev) => [newQ, ...prev])
}

onUpdateQuestion={(updated) =>
  setQuestions((prev) =>
    prev.map((q) => (q.id === updated.id ? updated : q))
  )
}

onDeleteQuestion={(id) =>
  setQuestions((prev) => prev.filter((q) => q.id !== id))
}
```

## 7. Reviewing a Question

This callback updates the selected question's review status, review note, and reviewer name.

```tsx
onReviewQuestion={(id: string, status: ReviewStatus, note: string) =>
  setQuestions((prev) =>
    prev.map((q) =>
      q.id === id
        ? {
            ...q,
            reviewStatus: status,
            reviewNote: note.trim() || undefined,
            reviewedBy: user?.name || 'Academic Reviewer',
          }
        : q
    )
  )
}
```

## 8. Accessibility Preferences

This effect stores accessibility preferences and applies the selected contrast, motion, and text-size settings to the document.

```tsx
useEffect(() => {
  window.localStorage.setItem(STORAGE_KEYS.a11y, JSON.stringify(a11y));

  const root = document.documentElement;
  root.classList.toggle('high-contrast', a11y.highContrast);
  root.classList.toggle('reduce-motion', a11y.reduceMotion);
  root.classList.remove('text-scale-lg', 'text-scale-xl');

  if (a11y.textScale === 'lg') root.classList.add('text-scale-lg');
  if (a11y.textScale === 'xl') root.classList.add('text-scale-xl');
}, [a11y]);
```

---

## Submission note

These examples are extracted from the supplied `src/App.tsx` file. The project also contains separate component, data, type, and utility files. If the faculty expects code for the complete login, database, or API implementation, include the relevant original files from those folders as well. Do not describe browser local storage as a backend database or claim that an API is implemented unless the corresponding source files confirm it.


# Additional Snippets from `src/components/LoginPanel.tsx`

The following examples are extracted from the `LoginPanel.tsx` source code supplied by the project team.

## 9. Role-Based Login Authentication

The login form calls `authenticateUser` with the selected role, entered identifier and password, student records, course/faculty data, academic officials, and reviewers. If authentication fails, an error message is displayed. If it succeeds, the authenticated user is passed to the parent application.

```tsx
const handleSubmit = (event: React.FormEvent) => {
  event.preventDefault();
  const result = authenticateUser(
    selectedRole,
    identifier,
    secret,
    students,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );

  if (!result.ok || !result.user) {
    setErrorMessage(result.error ?? 'Authentication failed. Please verify your credentials.');
    return;
  }

  setErrorMessage(null);
  onLoginSuccess(result.user);
};
```

## 10. Selecting Different User Roles

The login interface provides separate tabs for students, faculty, reviewers, and administrators. Selecting a role updates the selected role and clears the previously entered credentials and error message.

```tsx
const handleRoleSwitch = (nextRole: UserRole) => {
  onSelectRole(nextRole);
  setIdentifier('');
  setSecret('');
  setErrorMessage(null);
};
```

## 11. Show or Hide Password

This code toggles password visibility. When `showSecret` is true, the password input is displayed as text; otherwise, it is masked.

```tsx
const [showSecret, setShowSecret] = useState(false);

// Inside the password input:
<input
  id="login-secret"
  name="secret"
  type={showSecret ? 'text' : 'password'}
  value={secret}
  onChange={(e) => setSecret(e.target.value)}
  placeholder="Enter your password"
/>

// Visibility button:
<button
  type="button"
  aria-pressed={showSecret}
  aria-label={showSecret ? 'Hide password' : 'Show password'}
  onClick={() => setShowSecret((prev) => !prev)}
>
  {showSecret ? <EyeOff /> : <Eye />}
</button>
```

## 12. Login Form Error Feedback

When authentication fails, the component displays an accessible alert containing the error message.

```tsx
{errorMessage && (
  <div role="alert" aria-live="assertive">
    <p>Authentication Failed</p>
    <p>{errorMessage}</p>
  </div>
)}
```

## 13. Accessible Login Form Fields

The username and password fields use labels, required attributes, autocomplete hints, and controlled React state.

```tsx
<input
  id="login-identifier"
  name="identifier"
  type="text"
  autoComplete="username"
  required
  aria-required="true"
  value={identifier}
  onChange={(e) => setIdentifier(e.target.value)}
  placeholder={identifierPlaceholder}
/>

<input
  id="login-secret"
  name="secret"
  type={showSecret ? 'text' : 'password'}
  autoComplete="current-password"
  required
  aria-required="true"
  value={secret}
  onChange={(e) => setSecret(e.target.value)}
  placeholder="Enter your password"
/>
```

---

**Source coverage update:** This document now contains selected snippets from `src/App.tsx` and `src/components/LoginPanel.tsx`. The authentication logic itself is implemented in the imported `authenticateUser` function in `src/utils/qbmsLogic`; that function has not yet been inspected, so its internal validation rules are not reproduced here. The code supplied so far does not establish that a remote authentication API or backend is being used.

---

# 3. Tests for `src/utils/qbmsLogic.test.ts`

The following Node.js test cases cover student and faculty authentication, reviewer and administrator role separation, filtering, question validation, paper mark totals, faculty access restrictions, and reviewer approval visibility.

```ts
import test from 'node:test';
import assert from 'node:assert/strict';
import {
  ACADEMIC_OFFICIALS,
  ACADEMIC_REVIEWERS,
  COURSES_AND_FACULTY,
  INITIAL_QUESTIONS,
  STUDENT_ROSTER,
} from '../data/institutionalData';
import {
  authenticateUser,
  calculatePaperTotalMarks,
  filterQuestions,
  filterStudents,
  getAccessibleCourses,
  getAccessiblePapers,
  getAccessibleQuestions,
  validateQuestionInput,
} from './qbmsLogic';

test('student roster has exact 77 roll numbers from 2025DADBT10001 to 2025DADBT10077', () => {
  assert.equal(STUDENT_ROSTER.length, 77);
  assert.equal(STUDENT_ROSTER[0].rollNo, '2025DADBT10001');
  assert.equal(STUDENT_ROSTER[76].rollNo, '2025DADBT10077');
});

test('student authentication uses USERNAME@123 and rejects old passwords, dropped, or out-of-range roll numbers', () => {
  const validFirst = authenticateUser(
    'student',
    '2025dadbt10001',
    '2025DADBT10001@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(validFirst.ok, true);
  assert.equal(validFirst.user?.name, 'A VAISHNAVI');

  const oldSscRejected = authenticateUser(
    'student',
    '2025DADBT10001',
    '2317121914',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(oldSscRejected.ok, false);

  const valid31st = authenticateUser(
    'student',
    '2025DADBT10031',
    '2025dadbt10031@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(valid31st.ok, true);
  assert.equal(valid31st.user?.name, 'BODEMPUDI TEJASWI');

  const valid77th = authenticateUser(
    'student',
    '2025DADBT10077',
    '2025DADBT10077@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(valid77th.ok, true);
  assert.equal(valid77th.user?.name, 'GANDIKOTA SAI SIRI SUDHEERGA');

  const droppedStudent = authenticateUser(
    'student',
    '2025DADBT10014',
    '2025DADBT10014@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(droppedStudent.ok, false);
  assert.match(droppedStudent.error ?? '', /Dropped/i);

  const outOfRange = authenticateUser(
    'student',
    '2025DADBT10078',
    '2025DADBT10078@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(outOfRange.ok, false);
});

test('faculty authentication validates USERNAME@123 for Faculty ID, Course Code, or Name', () => {
  const rajaniById = authenticateUser(
    'faculty',
    'FAC-CSEL202',
    'FAC-CSEL202@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(rajaniById.ok, true);
  assert.equal(rajaniById.user?.name, 'K. RajaniDevi');

  const dharmarajanByName = authenticateUser(
    'faculty',
    'P V Dharmarajan',
    'P V Dharmarajan@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(dharmarajanByName.ok, true);
  assert.equal(dharmarajanByName.user?.id, 'FAC-HSMN103');

  const wrongFacultyPass = authenticateUser(
    'faculty',
    'FAC-CSEL202',
    '9948203275',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(wrongFacultyPass.ok, false);
});

test('reviewer and administrator roles are strictly separated and enforce USERNAME@123 passwords', () => {
  assert.equal(ACADEMIC_OFFICIALS.length, 4);
  assert.equal(ACADEMIC_REVIEWERS.length, 2);

  const hodAdmin = authenticateUser(
    'admin',
    'ADMIN-HOD',
    'ADMIN-HOD@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(hodAdmin.ok, true);
  assert.equal(hodAdmin.user?.role, 'admin');

  const hodByName = authenticateUser(
    'admin',
    'T. Sudheer',
    'T. Sudheer@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(hodByName.ok, true);
  assert.equal(hodByName.user?.id, 'ADMIN-HOD');

  const scholarAsAdminBlocked = authenticateUser(
    'admin',
    'Mounika',
    'Mounika@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(scholarAsAdminBlocked.ok, false);

  const scholarAsReviewer = authenticateUser(
    'reviewer',
    'Mounika',
    'Mounika@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(scholarAsReviewer.ok, true);
  assert.equal(scholarAsReviewer.user?.role, 'reviewer');
  assert.equal(scholarAsReviewer.user?.id, 'REV-SCHOLAR');

  const reviewerById = authenticateUser(
    'reviewer',
    'REV-INCHARGE',
    'REV-INCHARGE@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(reviewerById.ok, true);
  assert.equal(reviewerById.user?.name, 'K. RajaniDevi');
});

test('student and question filters narrow results accurately', () => {
  const droppedOnly = filterStudents(STUDENT_ROSTER, { search: '', status: 'Dropped' });
  assert.equal(droppedOnly.length, 3);

  const javaQuestions = filterQuestions(INITIAL_QUESTIONS, {
    search: '',
    courseCode: 'CSEL202',
    difficulty: 'ALL',
    questionType: 'ALL',
  });
  assert.ok(javaQuestions.length >= 2);
});

test('question validation catches missing fields and paper marks sum correctly', () => {
  const invalid = validateQuestionInput({
    courseCode: 'CSEL202',
    unit: '',
    topic: 'a',
    questionText: 'short',
    questionType: 'MCQ',
    difficulty: 'Easy',
    marks: 0,
    optionsText: 'Only one option',
    answer: '',
  });
  assert.ok(invalid.unit);
  assert.ok(invalid.topic);
  assert.ok(invalid.questionText);
  assert.ok(invalid.marks);
  assert.ok(invalid.optionsText);
  assert.ok(invalid.answer);

  const total = calculatePaperTotalMarks(['Q-101', 'Q-105'], INITIAL_QUESTIONS);
  assert.equal(total, 15);
});

test('logged-in faculty only sees their own assigned subject, questions, and papers', () => {
  const mathFacultyAuth = authenticateUser(
    'faculty',
    'FAC-MATL201',
    'FAC-MATL201@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(mathFacultyAuth.ok, true);
  assert.ok(mathFacultyAuth.user);

  const mathCourses = getAccessibleCourses(COURSES_AND_FACULTY, mathFacultyAuth.user);
  assert.equal(mathCourses.length, 1);
  assert.equal(mathCourses[0].code, 'MATL201');

  const mathQuestions = getAccessibleQuestions(
    INITIAL_QUESTIONS,
    COURSES_AND_FACULTY,
    mathFacultyAuth.user
  );
  assert.ok(mathQuestions.length > 0);
  assert.ok(mathQuestions.every((q) => q.courseCode === 'MATL201'));

  const samplePapers = [
    {
      id: 'PAPER-1',
      title: 'Math Mid-Term',
      courseCode: 'MATL201',
      examDate: '2026-10-28',
      duration: '90 Minutes',
      instructions: 'Answer all.',
      questionIds: ['Q-101'],
      createdBy: 'Ch. Nagaratmaiah',
      createdAt: '2026-10-01',
    },
    {
      id: 'PAPER-2',
      title: 'Java Mid-Term',
      courseCode: 'CSEL202',
      examDate: '2026-10-29',
      duration: '90 Minutes',
      instructions: 'Answer all.',
      questionIds: ['Q-105'],
      createdBy: 'K. RajaniDevi',
      createdAt: '2026-10-01',
    },
  ];
  const mathPapers = getAccessiblePapers(samplePapers, COURSES_AND_FACULTY, mathFacultyAuth.user);
  assert.equal(mathPapers.length, 1);
  assert.equal(mathPapers[0].courseCode, 'MATL201');

  // Non-faculty roles and guest retain access to all 9 courses
  const adminAuth = authenticateUser(
    'admin',
    'ADMIN-HOD',
    'ADMIN-HOD@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(getAccessibleCourses(COURSES_AND_FACULTY, adminAuth.user ?? null).length, 9);
  assert.equal(getAccessibleCourses(COURSES_AND_FACULTY, null).length, 9);
  assert.equal(
    getAccessibleQuestions(INITIAL_QUESTIONS, COURSES_AND_FACULTY, adminAuth.user ?? null).length,
    INITIAL_QUESTIONS.length
  );
});

test('students and guests only see reviewer-approved questions until a reviewer approves pending ones', () => {
  const studentAuth = authenticateUser(
    'student',
    '2025DADBT10001',
    '2025DADBT10001@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(studentAuth.ok, true);
  assert.ok(studentAuth.user);

  const reviewerAuth = authenticateUser(
    'reviewer',
    'REV-INCHARGE',
    'REV-INCHARGE@123',
    STUDENT_ROSTER,
    COURSES_AND_FACULTY,
    ACADEMIC_OFFICIALS,
    ACADEMIC_REVIEWERS
  );
  assert.equal(reviewerAuth.ok, true);
  assert.ok(reviewerAuth.user);

  const studentQuestionsBefore = getAccessibleQuestions(
    INITIAL_QUESTIONS,
    COURSES_AND_FACULTY,
    studentAuth.user
  );
  const guestQuestionsBefore = getAccessibleQuestions(
    INITIAL_QUESTIONS,
    COURSES_AND_FACULTY,
    null
  );
  const reviewerQuestions = getAccessibleQuestions(
    INITIAL_QUESTIONS,
    COURSES_AND_FACULTY,
    reviewerAuth.user
  );

  // Reviewer sees all questions (approved + pending)
  assert.equal(reviewerQuestions.length, INITIAL_QUESTIONS.length);
  // Students and guests ONLY see Approved questions
  assert.ok(studentQuestionsBefore.length > 0);
  assert.ok(studentQuestionsBefore.length < INITIAL_QUESTIONS.length);
  assert.ok(studentQuestionsBefore.every((q) => q.reviewStatus === 'Approved'));
  assert.equal(guestQuestionsBefore.length, studentQuestionsBefore.length);
  assert.equal(studentQuestionsBefore.some((q) => q.id === 'Q-102'), false);

  // Once reviewer approves Q-102, students immediately see Q-102
  const afterApproval = INITIAL_QUESTIONS.map((q) =>
    q.id === 'Q-102' ? { ...q, reviewStatus: 'Approved' as const, reviewedBy: 'K. RajaniDevi' } : q
  );
  const studentQuestionsAfterApproval = getAccessibleQuestions(
    afterApproval,
    COURSES_AND_FACULTY,
    studentAuth.user
  );
  assert.equal(studentQuestionsAfterApproval.length, studentQuestionsBefore.length + 1);
  assert.equal(studentQuestionsAfterApproval.some((q) => q.id === 'Q-102'), true);

  // If reviewer marks Q-102 as Needs Revision, students can no longer see it
  const afterRevision = afterApproval.map((q) =>
    q.id === 'Q-102' ? { ...q, reviewStatus: 'Needs Revision' as const } : q
  );
  const studentQuestionsAfterRevision = getAccessibleQuestions(
    afterRevision,
    COURSES_AND_FACULTY,
    studentAuth.user
  );
  assert.equal(studentQuestionsAfterRevision.some((q) => q.id === 'Q-102'), false);
});
```
