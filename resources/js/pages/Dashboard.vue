<script setup lang="ts">
    import AppLayout from '@/layouts/AppLayout.vue';
    import { dashboard } from '@/routes';
    import { type BreadcrumbItem } from '@/types';
    import { Head, Link } from '@inertiajs/vue3';
    import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
    import { Button } from '@/components/ui/button';
    import { ListTodo, CheckCircle2, Clock, TrendingUp, Check } from 'lucide-vue-next';
    import { computed } from 'vue';

    interface Task {
        id: number;
        title: string;
        description?:string;
        priority: 'low' | 'normal' | 'high';
        completed:boolean;
        created_at:string;
        list_id:number;
    }

    interface TodoList {
        id:number;
        name:string;
        color?:string;
        tasks_count:number;
        completed_task_count:number;
        created_at:string;
    }

    const props = defineProps <{
        lists:TodoList[];
        recentTasks:Task[];
        totalTasks:number;
        completedTasks:number;
        pendingTasks:number
    }>();

    const breadcrumbs : BreadcrumbItem[] = [
        {
            title: 'Dashboard',
            href: dashboard().url,
        },
    ];

    const completionRate = computed(()=>
    props.totalTasks > 0 ? Math.round((props.completedTasks / props.totalTasks) * 100) : 0
    );
</script>

<template>
    <Head title="Dashboard" />
    <AppLayout :breadcrumbs="breadcrumbs">
        <div class="p-6 space-y-6">
            <div>
                <h1 class="text-3xl font-bold">Dashboard</h1>
                <p class="text-muted-foreground">Overview of your tasks and lists</p>
            </div>

            <div class="grid gap-4 md:grid-cols-4">
                <Card>
                    <CardHeader class="flex flex-row items-center justify-between space-y-0 pb-2">
                        <CardTitle class="text-sm font-medium">
                            Total Lists
                        </CardTitle>
                        <ListTodo class="h-4 w-4 text-muted-foreground" />
                    </CardHeader>
                    <CardContent>
                        <p class="text-2xl font-bold">{{ lists.length }}</p>
                    </CardContent>
                </Card>

                <Card>
                    <CardHeader class="flex flex-row items-center justify-between space-y-0 pb-2">
                        <CardTitle class="text-sm font-medium">
                            Total Tasks
                        </CardTitle>
                        <TrendingUp class="h-4 w-4 text-muted-foreground" />
                    </CardHeader>
                    <CardContent>
                        <p class="text-2xl font-bold">{{ totalTasks }}</p>
                    </CardContent>
                </Card>

                <Card>
                    <CardHeader class="flex flex-row items-center justify-between space-y-0 pb-2">
                        <CardTitle class="text-sm font-medium">
                            Completed
                        </CardTitle>
                        <CheckCircle2 class="h-4 w-4 text-muted-foreground" />
                    </CardHeader>
                    <CardContent>
                        <p class="text-2xl font-bold">{{ completedTasks }}</p>
                    </CardContent>
                </Card>

                <Card>
                    <CardHeader class="flex flex-row items-center justify-between space-y-0 pb-2">
                        <CardTitle class="text-sm font-medium">
                            Completion Rate
                        </CardTitle>
                        <Clock class="h-4 w-4 text-muted-foreground" />
                    </CardHeader>
                    <CardContent>
                        <p class="text-2xl font-bold">{{ completionRate }}%</p>
                    </CardContent>
                </Card>
            </div>

            <div class="grid gap-6 md:grid-cols-2">
                <Card>
                    <CardHeader>
                        <div class="flex items-center justify-between">
                            <CardTitle>Your Lists</CardTitle>
                            <Link href="/lists">
                                <Button variant="outline" size="sm">View All</Button>
                            </Link>
                        </div>
                    </CardHeader>
                    <CardContent>
                        <div v-if="lists.length > 0" class="space-y-3">
                            <Link
                                v-for="list in lists"
                                :key="list.id"
                                :href="`/lists/${list.id}`"
                                class="block rounded-lg border p-3 hover:bg-accent transition-colors"
                            >
                                <div class="flex items-center justify-between">
                                    <div class="flex items-center gap-3">
                                        <div :class="['w-3 h-3 rounded-full', list.color ? `bg-${list.color}-500` : 'bg-gray-300']"></div>
                                        <p class="font-medium">{{ list.name }}</p>
                                        <p class="text-sm text-muted-foreground">
                                            {{ list.completed_task_count }} / {{ list.tasks_count }} completed
                                        </p>
                                    </div>
                                </div>
                                <span class="text-sm font-medium">{{  list.tasks_count }}</span>
                            </Link>
                        </div>
                        <div v-else class="text-center py-8 text-muted-foreground">
                            No lists yet
                        </div>
                    </CardContent>
                </Card>

                <Card>
                    <CardHeader>
                        <CardTitle>Recent Tasks</CardTitle>
                    </CardHeader>
                    <CardContent>
                        <div v-if="recentTasks.length > 0" class="space-y-3">
                            <div v-for="task in recentTasks" :key="task.id" class="rounded-lg border p-3 hover:bg-accent border transition-colors">
                                <div class="flex items-start gap-3">
                                    <div :class="['w-4 h-4 rounded-full mt-1 flex items-center justify-center', task.priority === 'high' ? 'bg-red-500' : task.priority === 'normal' ? 'bg-yellow-500' : 'bg-green-500']">
                                        <CheckCircle2 v-if="task.completed" class="w-3 h-3 text-white" />
                                    </div>
                                    <div class="flex-1">
                                        <p class="font-medium" :class="{ 'link-through text-muted-foreground' : task.completed}">{{ task.title }}</p>
                                        <p class="text-sm text-muted-foreground">{{ task.priority }}</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div v-else class="text-center py-8 text-muted-foreground">
                            No tasks yet
                        </div>
                    </CardContent>
                </Card>
            </div>
        </div>
    </AppLayout>
</template>
