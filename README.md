<?php

class DurganandKumarThakur extends LaravelDeveloper
{
    public function skills(): array
    {
        return [
            'backend'  => ['PHP', 'Laravel', 'REST APIs'],
            'database' => ['MySQL', 'Query Optimization'],
            'frontend' => ['JavaScript', 'HTML', 'CSS', 'Bootstrap', 'Tailwind'],
            'tools'    => ['Git', 'GitHub', 'Vite', 'Composer'],
        ];
    }

    public function mission(): string
    {
        return 'Building reliable, practical web applications.';
    }
}
