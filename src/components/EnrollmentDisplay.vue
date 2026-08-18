<script setup>
defineProps({
  enrollmentData: {
    type: Object,
    required: true
  }
});
</script>
<template>
    <h2>Enrollment Details</h2>
    <p><strong>Student Name:</strong> {{ enrollmentData.name }}</p>
    <p><strong>Student ID:</strong> {{ enrollmentData.studentId }}</p>
    <p><strong>Email:</strong> {{ enrollmentData.email }}</p>
    <p><strong>Course:</strong> {{ enrollmentData.course }}</p>
    <p><strong>Year Level:</strong> {{ enrollmentData.yearLevel }}</p>
    <p><strong>Enrollment Confirmation:</strong> {{ enrollmentData.confirmation ? 'Yes' : 'No' }}</p>
    <p><strong>Reason for Enrollment:</strong> {{ enrollmentData.reason }}</p>
</template>